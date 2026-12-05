# Escopo e contexto do sistema

| Campo | Valor |
|---|---|
| Status | Baseline conferida contra o repositório |
| Versão | 1.0 |
| Atualizado em | 2026-12-05 |
| Escopo | Implementação SIMON-64/128 v1 e contexto do trabalho |

## 1. Propósito

Registrar o que está presente no repositório e separar a implementação existente do escopo acadêmico descrito em `docs/.specs/enunciado.md`. Esta especificação descreve o baseline observado; não declara implementadas funcionalidades apenas previstas no enunciado.

## 2. Contexto do sistema

O repositório contém uma implementação VHDL iterativa do SIMON-64/128, um modelo C de referência, um gerador de vetores, um testbench de integração e relatórios de uma síntese anterior. O top-level recebe bloco, palavras da chave e sinais de controle; produz o estado cifrado e `done`.

```mermaid
flowchart LR
    Host[Host ou testbench] -->|clk, rst, start, key e plaintext| Top

    subgraph Top[simon_top_v1]
        Controlador[simon_ctrl] -->|sel_init, enable, round| Reg[Registradores de dados e chave]
        Reg -->|x_in, y_in, round_key| Rodada[simon_round]
        Reg -->|k0-k3, z_bit| KeyStep[simon_key_step]
        Rodada -->|next_x, next_y| Reg
        KeyStep -->|round_key e próxima chave| Reg
    end

    Top -->|ciphertext, done| Host
    subgraph Referência e vetores — fluxo independente do testbench VHDL
        Vetores["src/framework/test_vectors.h"] --> Gerador["src/framework/golden_vectors.c"]
        Modelo["src/kernels/simon64_128_ref.c"] --> Gerador
        Gerador --> Arquivo[src/golden_vectors.txt]
    end

    TB[tb_simon_v1: vetor oficial embutido] -->|estimula e compara| Top
```

O testbench VHDL não lê `src/golden_vectors.txt`: o vetor oficial usado nele está escrito diretamente em `src/vhdl/v1/tb_simon_v1.vhd`. O fluxo C gera cinco vetores SIMON no arquivo, independentemente da simulação VHDL.

## 3. Limites e capacidades

| Capacidade | Estado no repositório | Evidência | Observação |
|---|---|---|---|
| Cifra SIMON-64/128 | Implementada em C e na VHDL `v1` | `src/kernels/simon64_128_ref.c`; `src/vhdl/v1/*.vhd` | 64 bits de bloco, chave de 128 bits, palavras de 32 bits e 44 rodadas. |
| Arquitetura iterativa | Implementada | `src/vhdl/v1/simon_top_v1.vhd`, `src/vhdl/v1/simon_ctrl.vhd` | Uma rodada combinacional reutilizada por ciclo de cálculo. |
| Vetores SIMON de referência | Implementados | `src/framework/test_vectors.h`; `src/golden_vectors.txt` | Cinco casos gerados pelo modelo C; somente o vetor oficial está no testbench VHDL atual. |
| PRESENT-80 | Não há implementação confirmada | Busca em `src/`; `src/framework/test_vectors.h` contém apenas dados esperados PRESENT | Vetores de teste não constituem implementação do algoritmo. |
| Parcialmente desenrolada, totalmente desenrolada e pipeline | Requeridas pelo enunciado, não encontradas no RTL | `docs/.specs/enunciado.md`, seção 2.2; arquivos em `src/vhdl/` | Não são capacidades entregues pelo baseline atual. |
| Arquitetura bit-serial | Desafio opcional do enunciado, não encontrada no RTL | `docs/.specs/enunciado.md`, seção 9 | Não integra as variantes obrigatórias. |
| Síntese FPGA | Há relatórios versionados; não foi possível reproduzir nesta sessão | `data/simon_64_128-*.csv`; `src/vhdl/v1/simon_64_128.qsf` | Quartus não está disponível no ambiente de validação. |

## 4. Atores e fronteiras

- **Integrante/desenvolvedor:** estuda o algoritmo, planeja RTL, implementa variantes, valida e documenta resultados, conforme o enunciado.
- **Host/testbench:** fornece reset, chave, plaintext e `start`; observa ciphertext e `done`.
- **Ferramentas de desenvolvimento:** GHDL validou a simulação nesta sessão; Quartus é citado na configuração e nos relatórios históricos.
- **Fronteira do projeto:** não há, no código encontrado, driver de software, protocolo de comunicação externo, controle de placa ou interface de entrada/saída completa de aplicação.

### 4.1 Glossário

| Termo | Significado neste projeto |
|---|---|
| DUT | Design Under Test; o top-level VHDL estimulado pelo testbench. |
| FSM | Máquina de estados finitos que controla inicialização, cálculo e conclusão. |
| Golden vector | Par entrada/saída de referência usado para comparar uma cifra. |
| Iterativa | Organização que reutiliza uma unidade de rodada em ciclos sucessivos. |
| DSE | Design Space Exploration; comparação experimental entre organizações arquiteturais. |
| Fmax | Frequência máxima reportada pela ferramenta de síntese/análise temporal nas condições declaradas. |
| Throughput/vazão | Quantidade de dados processada por unidade de tempo; distinta da latência de um bloco. |

## 5. Fontes principais

- `docs/.specs/enunciado.md` — escopo acadêmico e critérios do trabalho.
- `README.md` — breve mapa dos arquivos.
- `src/vhdl/v1/simon_top_v1.vhd` — interface e integração.
- `src/vhdl/v1/simon_ctrl.vhd`, `simon_round.vhd`, `simon_key_step.vhd` — FSM, rodada e expansão de chave.
- `src/kernels/simon64_128_ref.c` — referência C.
- `src/framework/test_vectors.h`, `src/framework/golden_vectors.c`, `src/golden_vectors.txt` — vetores.
- `src/vhdl/v1/tb_simon_v1.vhd` — validação VHDL existente.
- `src/vhdl/v1/simon_64_128.qsf`, `data/simon_64_128-*.csv` — alvo e resultados históricos.

## 6. Pendências e divergências identificadas

| ID | Questão | Evidências | Tratamento nesta baseline |
|---|---|---|---|
| DEC-001 | Qual versão do Quartus deve ser considerada normativa? | Enunciado menciona 13.1; `.qsf` e relatórios indicam 13.0 SP1/13.0.1. | Mantidas ambas as informações; a versão correta para as próximas medições precisa ser decidida. |
| DEC-002 | O projeto deve evoluir para PRESENT-80 ou manter SIMON-64/128? | O enunciado permite a escolha de um algoritmo por equipe; este repositório implementa SIMON. | A especificação do baseline limita o hardware entregue a SIMON-64/128. |
| DEC-003 | As demais arquiteturas serão implementadas neste repositório? | São parte da exploração prevista no enunciado, mas não há RTL correspondente em `src/vhdl/`. | Registradas como escopo acadêmico ainda não comprovado/implementado. |
| DEC-004 | Como será medida a potência de forma comparável? | O relatório atual declara baixa confiança e ausência de dados suficientes de atividade. | A medição atual é apenas baseline, não critério de aceite. |
| DEC-005 | O mapa de diretórios do README está atualizado? | `README.md` descreve `docs/` como RTL, mas os fontes VHDL estão em `src/vhdl/` e `docs/` contém enunciado/specs. | Divergência documental registrada; não alterada nesta tarefa. |
