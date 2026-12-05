# Requisitos funcionais observados — SIMON-64/128 v1

| Campo | Valor |
|---|---|
| Status | Baseline conferida por inspeção RTL e simulação de integração |
| Versão | 1.0 |
| Atualizado em | 2026-12-05 |
| Escopo | Comportamento implementado em `src/vhdl/v1/` |

## 1. Convenções e limites

Os requisitos da seção 3 descrevem exclusivamente o comportamento encontrado no RTL; não ampliam o escopo para PRESENT-80 ou para arquiteturas não presentes. “Verificado por inspeção” não equivale a teste individual do módulo. A evidência de simulação automatizada atualmente cobre reset e um único vetor funcional oficial no top-level. A seção 4 registra lacunas do enunciado, não funcionalidades nem requisitos implementados no sistema atual.

## 2. Fluxo de controle e cálculo

```mermaid
flowchart TD
    Reset([rst = 1]) --> Init[INICIO: estado/counter resetados; entradas podem ser carregadas]
    Init -->|start = 0 na borda ativa| Init
    Init -->|start = 1 na borda ativa| Calc[CALCULO: executa uma rodada por borda]
    Calc -->|round_reg < 43| Calc
    Calc -->|round_reg = 43: executa a rodada final| Ready[PRONTO: done = 1]
    Ready -->|start = 0| Ready
    Ready -->|start = 1 na borda ativa| Init
```

O contador representa o índice da rodada no key schedule. A borda que deixa `round_reg = 43` executar também calcula a rodada 43; `done` sobe quando a FSM entra em `PRONTO`.

## 3. Requisitos do comportamento implementado

| ID | Estado | Requisito/fato observável | Fonte | Verificação |
|---|---|---|---|---|
| RF-001 | Implementado | `rst` é assíncrono e ativo em nível alto; coloca a FSM em `INICIO`, zera o contador e zera os registradores de dados e de chave. | `src/vhdl/v1/simon_ctrl.vhd`, processo de estado; `src/vhdl/v1/simon_top_v1.vhd`, processo dos registradores | `VER-003` valida `done=0` e ciphertext zero após reset; inspeção RTL confirma a polaridade, assincronicidade e zeragem dos registradores de chave. |
| RF-002 | Implementado | Em `INICIO`, a cada borda de subida, carrega `plaintext(63 downto 32)` em `reg_x` e `plaintext(31 downto 0)` em `reg_y`. | `src/vhdl/v1/simon_top_v1.vhd`, processo de registradores | Inspeção RTL; sequência inicial do `src/vhdl/v1/tb_simon_v1.vhd`. |
| RF-003 | Implementado | Em `INICIO`, se `key_we='1'`, grava `key_in` no registrador indicado por `key_addr`: `00→k0`, `01→k1`, `10→k2`, `11→k3`. | `src/vhdl/v1/simon_top_v1.vhd`, `case key_addr` | Inspeção RTL confirma o mapeamento; `src/vhdl/v1/tb_simon_v1.vhd` escreve as quatro palavras e a cifra oficial valida a combinação integrada. |
| RF-004 | Implementado | Em `CALCULO`, cada borda ativa atualiza os dados por `x' = y XOR F(x) XOR k0` e `y' = x`. | `src/vhdl/v1/simon_round.vhd`; integração em `src/vhdl/v1/simon_top_v1.vhd` | `VER-004`: vetor oficial de integração. Não há teste isolado de `simon_round`. |
| RF-005 | Implementado | A função da rodada é `F(x) = (ROTL32(x,1) AND ROTL32(x,8)) XOR ROTL32(x,2)`. | `src/vhdl/v1/simon_round.vhd`; `src/kernels/simon64_128_ref.c` | `VER-004` no top-level; inspeção RTL. |
| RF-006 | Implementado | A subchave da rodada é o valor corrente de `k0`; ao fim de cada borda de cálculo, a janela de chave avança. | `src/vhdl/v1/simon_key_step.vhd`; `src/vhdl/v1/simon_top_v1.vhd` | `VER-004`; sem teste isolado do key schedule. |
| RF-007 | Implementado | O key schedule calcula `t = ROTR32(k3,3) XOR k1`; `k3' = k0 XOR t XOR ROTR32(t,1) XOR 0xFFFFFFFC XOR z3[round]`; então desloca `k0' = k1`, `k1' = k2`, `k2' = k3`. | `src/vhdl/v1/simon_key_step.vhd`; referência `src/kernels/simon64_128_ref.c` | `VER-004`; inspeção; `VER-002` valida o modelo C, não cada estado interno VHDL. |
| RF-008 | Implementado | O contador percorre as 44 rodadas, de 0 a 43, e seleciona `z3` usando o bit de índice `round`, começando pelo bit menos significativo. | `src/vhdl/v1/simon_ctrl.vhd`; `src/vhdl/v1/simon_top_v1.vhd`; constante `SIMON_Z3` | `VER-004`; inspeção. |
| RF-009 | Implementado | `done` é baixo em `INICIO` e `CALCULO` e alto em `PRONTO`; o estado `PRONTO` permanece enquanto `start` não for amostrado alto. | `src/vhdl/v1/simon_ctrl.vhd`, lógica de próximo estado e saídas | Inspeção RTL. O testbench observa `done` alto para a cifra oficial. |
| RF-010 | Implementado | `ciphertext` reflete continuamente `reg_x & reg_y`; portanto, durante cálculo, representa também os estados intermediários, e após a rodada final contém a saída da cifra. | `src/vhdl/v1/simon_top_v1.vhd`, atribuição concorrente `ciphertext <= reg_x & reg_y` | Reset e vetor oficial em `VER-003`/`VER-004`; comportamento intermediário confirmado por inspeção apenas. |

## 4. Lacunas perante o enunciado — não implementadas no baseline

| ID | Estado no sistema | Escopo acadêmico relacionado | Fonte | Evidência no repositório |
|---|---|---|---|---|
| GAP-001 | Não implementado | Variantes parcialmente desenrolada (quatro rodadas por ciclo), totalmente desenrolada e pipeline; a variante iterativa SIMON v1 já está implementada. | `docs/.specs/enunciado.md`, seção 2.2 | Não há RTL dessas três variantes em `src/vhdl/`. |
| GAP-002 | Não implementado | O enunciado permite que uma equipe escolha PRESENT-80 como algoritmo-alvo. | `docs/.specs/enunciado.md`, seções 1 e 3 | Não há kernel C ou RTL PRESENT; existem apenas vetores PRESENT em `src/framework/test_vectors.h`. |
| GAP-003 | Opcional e não implementado | Desafio de arquitetura bit-serial/multiciclo, sujeito a requisitos técnicos definidos pelo professor. | `docs/.specs/enunciado.md`, seção 9 | Não há implementação no repositório. |

## 5. Comportamentos não especificados como contrato externo

- O top-level não oferece `ready`, `busy`, `key_valid`, `ciphertext_valid` ou sinal de erro.
- `start` é lido pela FSM nos estados `INICIO` e `PRONTO`; em `CALCULO` não altera a transição de estado. Não há especificação externa de rejeição/armazenamento de um pedido durante cálculo.
- O `key_we` e os dados externos de entrada só são usados no ramo de inicialização; não há confirmação de chave carregada.
- Não há requisito de proteção, zeroização de chave após uso, decifração ou tratamento de valores inválidos.
- Estes itens descrevem ausência de interface/requisito observado; não estabelecem comportamento desejado para futuras versões.
