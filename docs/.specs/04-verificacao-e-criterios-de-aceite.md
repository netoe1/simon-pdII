# Verificação e critérios de aceite — baseline SIMON-64/128 v1

| Campo | Valor |
|---|---|
| Status | Validação executada; cobertura funcional parcial |
| Versão | 1.0 |
| Atualizado em | 2026-12-05 |
| Escopo | Modelo C, vetores disponíveis e testbench VHDL existente |

## 1. Fluxo de validação

```mermaid
flowchart LR
    Inputs["src/framework/test_vectors.h: cinco casos SIMON"] --> C[Modelo C de referência]
    C --> Generated[src/golden_vectors.txt]
    Inputs --> TB[tb_simon_v1: apenas vetor oficial embutido]
    TB --> DUT[simon_top_v1]
    DUT --> Compare[Assert do ciphertext e observação de done]
    Compare -->|Aprovado| Pass([Vetor oficial aprovado])
    Compare -->|Divergente| Fail([Falha de validação])
```

Os vetores gerados pelo modelo C não são consumidos automaticamente pelo testbench VHDL. A seta entre o arquivo de vetores e a simulação não existe no código atual.

## 2. Comandos reproduzidos

Executados a partir da raiz do repositório, com GCC e GHDL disponíveis:

```sh
set -e
mkdir -p /tmp/simon-pdII-c
gcc -std=c11 -Wall -Wextra -Werror -Isrc/framework \
  src/framework/golden_vectors.c src/kernels/simon64_128_ref.c \
  -o /tmp/simon-pdII-c/golden_vectors
(cd /tmp/simon-pdII-c && ./golden_vectors)
cmp src/golden_vectors.txt /tmp/simon-pdII-c/golden_vectors.txt
```

```sh
set -e
mkdir -p /tmp/simon-pdII-ghdl
ghdl -a --std=08 --workdir=/tmp/simon-pdII-ghdl \
  src/vhdl/v1/simon_round.vhd \
  src/vhdl/v1/simon_key_step.vhd \
  src/vhdl/v1/simon_ctrl.vhd \
  src/vhdl/v1/simon_top_v1.vhd \
  src/vhdl/v1/tb_simon_v1.vhd
ghdl -e --std=08 --workdir=/tmp/simon-pdII-ghdl tb_simon_v1
ghdl -r --std=08 --workdir=/tmp/simon-pdII-ghdl tb_simon_v1 \
  --stop-time=2us --assert-level=error \
  > /tmp/simon-pdII-ghdl/run.log 2>&1
grep -F '[APROVADO] SIMON64_128_OFFICIAL' /tmp/simon-pdII-ghdl/run.log
```

Para uso automatizado, a saída da simulação deve incluir explicitamente `[APROVADO] SIMON64_128_OFFICIAL`; código de saída zero após `--stop-time` sozinho não demonstra que o testbench alcançou `done`.

## 3. Resultados observados nesta revisão

| ID | Verificação | Estímulo/resultado esperado | Resultado observado |
|---|---|---|---|
| VER-001 | Compilar referência C com avisos tratados como erro | Compilar `src/framework/golden_vectors.c` e `src/kernels/simon64_128_ref.c` com GCC C11 | Aprovado; compilação sem avisos/erros. |
| VER-002 | Regenerar vetores SIMON | Gerar cinco resultados e comparar com `src/golden_vectors.txt` | Aprovado; os cinco vetores regenerados coincidem byte a byte com o arquivo versionado. |
| VER-003 | Reset no top-level VHDL | Após reset, `done=0` e ciphertext zero | Aprovado pelo testbench existente. |
| VER-004 | Vetor oficial no top-level VHDL | Chave `1B1A1918131211100B0A090803020100`, plaintext `656B696C20646E75`; ciphertext esperado `44C8FC20B9DFA07A` | Aprovado em GHDL; mensagem `[APROVADO] SIMON64_128_OFFICIAL` em 992 ns da simulação. |
| VER-009 | Aprovado | Pipeline v4 com top-level renomeado | Compilar `simon_round.vhd`, `simon_key_step.vhd`, `simon_top_v4.vhd` e `tb_simon_v4.vhd`; executar reset, cinco vetores e fluxo contínuo | Nenhum erro de compilação; todos os ciphertexts e sinais `done` devem corresponder ao testbench existente | GHDL LLVM 4.1.0 aprovou reset, cinco vetores e os dois blocos contínuos; execução terminou em 5892 ns sem asserts de erro |

### 3.1 Vetores C conferidos

| Nome | Chave (128 bits) | Plaintext (64 bits) | Ciphertext gerado |
|---|---|---|---|
| `SIMON64_128_OFFICIAL` | `1B1A1918131211100B0A090803020100` | `656B696C20646E75` | `44C8FC20B9DFA07A` |
| `SIMON64_128_ZERO_PLAIN` | `1B1A1918131211100B0A090803020100` | `0000000000000000` | `97EEB55290AABC32` |
| `SIMON64_128_ZERO_KEY` | `00000000000000000000000000000000` | `656B696C20646E75` | `2ADD22B74AAEDAC1` |
| `SIMON64_128_ALT_PATTERN` | `AAAAAAAA55555555AAAAAAAA55555555` | `55555555AAAAAAAA` | `1FF2AB25B0A01C4A` |
| `SIMON64_128_RANDOM_1` | `DEADBEEFCAFEBABE123456789ABCDEF0` | `0123456789ABCDEF` | `3B707D90128C5400` |

Esses resultados validam o modelo C contra o arquivo de vetores versionado. Somente o primeiro é usado pelo testbench VHDL.

## 4. Cobertura existente e lacunas

- `src/vhdl/v1/tb_simon_v1.vhd` verifica um reset e um vetor funcional oficial; não itera os cinco vetores do gerador.
- Não há testbench individual para `simon_round`, `simon_key_step` ou `simon_ctrl`; o vetor oficial verifica os módulos integrados no top-level.
- Não há teste de múltiplas cifras consecutivas, escrita de chave durante cálculo, `start` enquanto ocupado, todas as combinações de endereço, ou estados intermediários do ciphertext.
- O testbench aguarda `done` sem timeout interno. A simulação desta revisão usou `--stop-time=2us` e observou explicitamente a mensagem de aprovação.
- GHDL emitiu avisos `NUMERIC_STD` sobre metavalores/`TO_INTEGER` durante os deltas iniciais em 0 ms, antes de o reset assíncrono propagar. A simulação prosseguiu e os asserts do testbench passaram.
- `tests/simon-64-128-v1.mpf` contém caminhos absolutos de uma máquina Windows (`Z:/simon-64-128/...`); a execução reproduzida usou os fontes atuais diretamente com GHDL.
- Quartus não está instalado neste ambiente; os relatórios existentes não foram regenerados nesta revisão.
- Os vetores PRESENT do cabeçalho não têm referência C nem testbench VHDL correspondentes no escopo encontrado.

## 5. Critérios pendentes para uma regressão completa

| ID | Estado | Caso necessário | Critério objetivo |
|---|---|---|---|
| VER-005 | Pendente | Aplicar os cinco vetores SIMON ao DUT VHDL | Cada ciphertext deve coincidir com `src/golden_vectors.txt`; cada execução deve terminar dentro de timeout definido. |
| VER-006 | Pendente | Testes isolados da rodada e do key step | Saídas combinacionais para casos dirigidos devem coincidir com os cálculos da referência C. |
| VER-007 | Pendente | Controle e reuso do top-level | Testar reset, carga de todas as palavras, `start`, 44 rodadas, `done` e uma segunda operação, com expectativa temporal explícita. |
| VER-008 | Pendente | Síntese reprodutível | Executar com versão Quartus decidida e EP3C25F324C6; registrar ferramenta, condições e relatórios. |
