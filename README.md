# SEP-57 / T-REX — otimização mínima do dispatcher de compliance (kind mask)

Este repositório é uma cópia do OpenZeppelin Stellar Contracts no commit
`a3725b841f2209cb686e7597258b71e852c928f1` (14/12/2026) com **uma alteração
mínima** em um único arquivo de produção:

`packages/tokens/src/rwa/compliance/storage.rs`

O objetivo é mostrar, de forma pequena e reproduzível, uma otimização no
despacho dos módulos de compliance do SEP-57/T-REX.

---

## 1. Para quem nunca viu SEP-57/T-REX

- **Stellar/Soroban**: uma blockchain onde contratos inteligentes são escritos em Rust.
  Cada operação consome **CPU instructions** (medidas pelo `Env`/`cost_estimate`).
- **SEP-57 / T-REX** é o padrão de token RWA (Real World Asset) na Stellar, no
  estilo ERC-3643/T-REX. Um token RWA tem regras de conformidade ("compliance").
- **Compliance** é um contrato separado. O token RWA chama esse contrato em três
  momentos (hooks):
  - `transferred` — quando há transferência;
  - `created` — quando há mint;
  - `destroyed` — quando há burn.
- Cada hook pode ter vários **módulos de compliance** registrados (por exemplo:
  país permitido, país restrito, limite de tempo, allowlist, saldo máximo,
  lockup inicial). O contrato de compliance faz uma **chamada cross-contract**
  para cada módulo registrado; chamadas entre contratos são caras em CPU.
- Toda transferência leva um **`TransferKind`**:
  - `Standard`: o dono transfere;
  - `Delegated(spender)`: um autorizado transfere;
  - `Forced`: transferência forçada/ordem judicial;
  - `Recovery`: migração de carteira perdida para a nova carteira.

### O problema que a otimização resolve

Vários módulos já fazem, na primeira linha do `on_transfer`, algo assim:

```rust
match kind {
    TransferKind::Forced | TransferKind::Recovery => return,
    TransferKind::Standard | TransferKind::Delegated(_) => {}
}
```

Ou seja: **eles já ignoram Forced/Recovery**, mas o dispatcher ainda faz a
chamada cross-contract para eles, só para recebê-los de volta imediatamente.
Outros módulos, como `max_balance` e `initial_lockup_period`, realmente fazem
alguma coisa em Forced/Recovery e continuam precisando ser chamados.

---

## 2. O que é `kind_mask`?

No registro de cada módulo agora existe:

```rust
pub struct ModuleEntry {
    pub address: Address,
    pub kind_mask: u32,
}
```

`kind_mask` é um número de 2 bits que declara para quais tipos privilegiados o
módulo precisa ser chamado:

| Máscara | Binário | Significado |
|---|---|---|
| `KIND_MASK_ALL` | `0b11` | aceita Forced **e** Recovery (padrão de todo módulo novo) |
| `KIND_MASK_FORCED` | `0b01` | aceita Forced; pula Recovery |
| `KIND_MASK_RECOVERY` | `0b10` | aceita Recovery; pula Forced |
| `0b00` | `0b00` | pula Forced e Recovery |

No `transferred()` o dispatcher faz:

```rust
if matches!(kind, TransferKind::Forced | TransferKind::Recovery)
    && entry.kind_mask & kind_bit(&kind) == 0
{
    continue;
}
```

Se o tipo é Forced/Recovery e o bit não está na máscara, o módulo é **pulado
sem construir o cliente e sem fazer a chamada cross-contract**. Módulos com o
bit ligado continuam sendo chamados normalmente. `Standard` e `Delegated` não
são filtrados por esta máscara (são sempre chamados).

> Importante: a máscara **não escolhe política de compliance**. Quem decide se
> um módulo deve ou não agir em Forced continua sendo o código do módulo. A
> máscara apenas evita pagar a chamada para um módulo que já retornaria sem
> fazer nada.

---

## 3. Como usar / configurar

### Registrar um módulo (comportamento antigo preservado)

```rust
add_module_to(&e, ComplianceHook::Transferred, module_address);
```

Todo módulo novo entra com `kind_mask = KIND_MASK_ALL (0b11)`: é chamado em
todos os tipos, exatamente como antes. Por isso a mudança é compatível por
padrão.

### Alterar a máscara de um módulo já registrado

```rust
// Ex.: módulo que só faz sentido em Standard/Delegated e que deve ser pulado
// em Forced/Recovery:
set_module_kind_mask(&e, ComplianceHook::Transferred, &module, 0b00);

// Ex.: módulo que só quer observar Recovery (pula Forced):
set_module_kind_mask(&e, ComplianceHook::Transferred, &module, 0b10);

// Ex.: módulo que atua em Forced (pula Recovery):
set_module_kind_mask(&e, ComplianceHook::Transferred, &module, 0b01);

// Ex.: atende os dois:
set_module_kind_mask(&e, ComplianceHook::Transferred, &module, 0b11);
```

> **Atenção de segurança:** `set_module_kind_mask` é uma função de baixo nível
> sem `require_auth` interna, igual a `add_module_to`/`remove_module_from`.
> Quem expõe essa configuração deve proteger com autorização/admin. Máscara
> errada (por exemplo, marcar `0b00` num módulo que deveria validar Forced) pode
> pular uma verificação que deveria rodar: isso é erro de configuração. A
> máscara não valida bits e não emite evento nesta versão mínima.

---

## 4. Arquivos alterados / mapa deste repositório

Alteração de produção (um arquivo):

- `packages/tokens/src/rwa/compliance/storage.rs`:
  - `ModuleEntry { address, kind_mask }`;
  - constantes de bit e função `kind_bit`;
  - `get_hook_entries` (leitura com TTL);
  - `get_modules_for_hook` agora devolve os endereços a partir das entradas;
  - `set_module_kind_mask` para configurar a máscara;
  - `add_module_to` / `remove_module_from` usam `ModuleEntry`;
  - `transferred()` pula módulos quando o tipo é Forced/Recovery e o bit não
    está na máscara;
  - `created()` / `destroyed()` usam o novo formato de entrada.

Testes/harness adicionados (para reproduzir os números):

- `packages/tokens/src/rwa/compliance/test.rs`:
  - `bench_compliance_forced_hook_all` — 5 módulos, máscara ALL (sem filtro);
  - `bench_compliance_forced_hook` — 5 módulos, 4 com máscara `0b10` (pulam
    Forced) e 1 chamado;
  - `kind_mask_skips_only_exempt_modules_for_forced` — teste funcional: módulo
    com máscara sem Forced não é chamado (usa mock que rejeita valor ímpar).

Explicação detalhada e diff linha por linha: `EXPLICACAO.pdf`.

---

## 5. Como rodar o harness e ver os números

Na raiz do repositório:

```bash
cargo test -p stellar-tokens rwa::compliance::test::bench_compliance_forced_hook -- --nocapture
```

Saída esperada (nesta versão mínima):

```text
BENCH_HOOKMASK all5=141343
BENCH_HOOKMASK forced5=80517
```

Teste funcional:

```bash
cargo test -p stellar-tokens kind_mask_skips_only_exempt_modules_for_forced
```

Suíte de compliance completa:

```bash
cargo test -p stellar-tokens rwa::compliance
```

### O que significam os números

O benchmark mede `e.cost_estimate().budget().cpu_instruction_cost()` em um
ambiente Soroban de teste, com 5 módulos mock, limites de recurso desligados e
a chamada direta ao dispatcher `transferred(Forced)`.

- **Baseline (código original, sem a otimização): 134.803 CPU.**
  Esse número é medido rodando o mesmo cenário de 5 módulos no código original
  `a3725b8` (sem `ModuleEntry`).
- **Com a otimização, 4 dos 5 módulos filtrados: 80.517 CPU.**
  Redução: `(80517 - 134803) / 134803 = −40,27%`.
- **Com a otimização, máscara ALL (todos aceitam todos os tipos): 141.343 CPU.**
  Overhead: `(141343 - 134803) / 134803 = +4,85%`.

Ou seja:

- **Ganho:** quando existem módulos que não atuam em Forced/Recovery, pular as
  chamadas cross-contract deles reduz instruções de CPU (nesta medição,
  134.803 → 80.517, **−40,27%**).
- **Overhead:** quando **nenhum** módulo é filtrado (todos têm máscara ALL),
  o campo/caminho novo custa mais (134.803 → 141.343, **+4,85%**). O ganho é
  condicional ao perfil de módulos instalados, não é universal.
- Se você viu valores aproximados como “≈36%” e “≈6%”: são arredondamentos de
  medições diferentes do protótipo original de pesquisa (que deu −38,82% e
  +7,06%). Nesta versão mínima, com o harness incluído, os valores medidos são
  os acima.

> **Ressalvas:** é um microbenchmark do dispatcher, com módulos mock e limites
> de recurso desligados; não mede fee/taxa em rede, nem token RWA completo com
> módulos reais, nem storage/rent end-to-end. Para produção seria necessário
> medir com módulos reais e na rede local/testnet.

---

## 6. Limitações e riscos desta versão mínima

1. **Máscara é configuração confiada ao admin.** `set_module_kind_mask` não faz
   autorização interna, não valida bits/zero, não emite evento e ignora
   silenciosamente módulo inexistente. Máscara errada pode causar bypass de uma
   verificação que deveria rodar.
2. **Só Forced/Recovery são filtrados.** `Standard` e `Delegated` sempre chamam
   todos os módulos; os bits `0b01`/`0b10` se referem apenas a Forced/Recovery.
3. **Sem migração de storage legado nesta versão mínima.** A chave
   `HookModules` passou a guardar `Vec<ModuleEntry>` em vez de `Vec<Address>`;
   em uma versão de produção seria preciso fallback/migração para entradas
   antigas (no protótipo de pesquisa completo havia leitura legada com
   `KIND_MASK_ALL`).
4. **Protótipo de pesquisa, não submetido upstream.** A ideia vizinha já existe
   em ERC-8473/T-REX v5/módulos kind-aware do próprio OpenZeppelin; a
   contribuição aqui é a implementação/medição específica neste dispatcher.
5. **Sem validação end-to-end** com módulos reais (`country_allow`,
   `country_restrict`, `transfer_allow`, `time_transfers_limits`, `max_balance`,
   `initial_lockup_period`), local chain ou fee.

---

## 7. Relação com o bug (outro repositório)

Em outro repositório (`sep57-forced-self-fix-minimal`) está a correção de um bug
separado: `forced_transfer(from == to)` descongelava tokens (60→35 com chamada
65) e consumia locks (80→0) sem mover saldo. Não é necessário para esta
otimização; os dois trabalhos são independentes.
