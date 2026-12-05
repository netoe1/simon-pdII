# Interfaces e temporização — SIMON-64/128 v1

| Campo | Valor |
|---|---|
| Status | Conferida contra as entidades VHDL |
| Versão | 1.0 |
| Atualizado em | 2026-12-05 |
| Escopo | Portas de `simon_top_v1` e protocolo observado |

## 1. Portas do top-level

| Sinal | Direção | Largura | Significado observado | Condições de uso |
|---|---|---:|---|---|
| `clk` | Entrada | 1 | Clock síncrono da FSM e dos registradores datapath | Operações síncronas ocorrem na borda de subida. |
| `rst` | Entrada | 1 | Reset assíncrono ativo alto | Zera FSM, contador e registradores internos. |
| `start` | Entrada | 1 | Pedido de início/reinício amostrado pela FSM | Em `INICIO`, alto na borda leva a `CALCULO`; em `PRONTO`, leva a `INICIO`. É ignorado pela lógica de transição durante `CALCULO`. |
| `key_we` | Entrada | 1 | Habilita gravação de uma palavra da chave | Só é consumido no estado `INICIO`, na mesma borda em que plaintext é carregado. |
| `key_addr` | Entrada | 2 | Seleciona palavra de 32 bits da chave | `00=k0`, `01=k1`, `10=k2`, `11=k3`. |
| `key_in` | Entrada | 32 | Palavra da chave a gravar | Deve ser apresentada junto com `key_we` e `key_addr` na borda usada para gravação. |
| `plaintext` | Entrada | 64 | Bloco em claro | `plaintext[63:32]` vai para `reg_x`; `plaintext[31:0]` vai para `reg_y`. A entrada é carregada em todas as bordas enquanto a FSM está em `INICIO`. |
| `ciphertext` | Saída | 64 | Concatenação `reg_x & reg_y` | Atualiza a cada ciclo de cálculo e não tem sinal de validade separado. |
| `done` | Saída | 1 | Indicação de estado `PRONTO` | Sobe quando a FSM termina as 44 rodadas; permanece alto enquanto não houver `start` que faça a FSM sair de `PRONTO` nem reset ativo. |

## 2. Máquina de estados

```mermaid
stateDiagram-v2
    [*] --> INICIO: rst = 1
    INICIO --> INICIO: start=0; carrega plaintext e zera contador
    INICIO --> CALCULO: start=1; carrega plaintext
    CALCULO --> CALCULO: round_reg < 43, executa uma rodada
    CALCULO --> PRONTO: round_reg=43, executa rodada 43
    PRONTO --> PRONTO: start = 0
    PRONTO --> INICIO: start = 1 na borda de subida
```

O reset assíncrono também pode levar a FSM de qualquer estado a `INICIO`. O diagrama não estabelece um protocolo formal de handshake externo: não existem sinais `ready` ou `valid`.

## 3. Sequência de uma operação

```mermaid
sequenceDiagram
    participant H as Host ou testbench
    participant D as simon_top_v1
    participant C as simon_ctrl
    H->>D: rst=1
    Note over D: Estado INICIO; registradores internos zerados
    H->>D: Apresenta plaintext e escreve k0, k1, k2, k3 em ciclos de INICIO
    H->>D: start=1 amostrado em borda de subida
    D->>C: A FSM transita para CALCULO
    loop 44 bordas de subida de cálculo
        C->>D: Índice de rodada e enable
        D->>D: Atualiza dados com uma rodada e avança o key schedule
    end
    C-->>H: done=1 após a borda da rodada 43
    D-->>H: ciphertext = reg_x & reg_y
```

### 3.1 Regras derivadas do RTL

1. Enquanto em `INICIO`, cada borda de subida carrega o plaintext corrente, independentemente de `start`.
2. No mesmo estado, `key_we='1'` grava somente a palavra selecionada; quatro palavras são carregadas em quatro ciclos no testbench existente.
3. Na borda em que `start` é amostrado alto em `INICIO`, o datapath ainda executa a ação de `INICIO` e a FSM transita para `CALCULO`.
4. As 44 rodadas ocupam 44 bordas de subida posteriores à borda que amostrou o `start`; a última borda processa o índice 43 e a FSM passa a apresentar `done='1'`.
5. Ao sair de `PRONTO` por `start`, a FSM entra em `INICIO`; a nova amostra de plaintext ocorre em uma borda posterior em `INICIO`.

As regras acima são derivadas da implementação, não um protocolo validado para todos os padrões de `start`. O testbench atual verifica somente uma sequência de carga e uma cifra.

## 4. Interface interna do controlador

| Sinal | Direção no controlador | Largura | Função |
|---|---|---:|---|
| `sel_init` | Saída | 1 | Seleciona carga de entradas no top-level em `INICIO`. |
| `enable` | Saída | 1 | Habilita registradores; alto em `INICIO` e `CALCULO`. |
| `done` | Saída | 1 | Indica `PRONTO`. |
| `round` | Saída | 6 | Contador apresentado ao seletor de `SIMON_Z3`. |

## 5. Limitações temporais

- Frequência do clock do testbench: período de 20 ns (50 MHz), apenas para simulação.
- A temporização acima não é um limite de frequência do hardware.
- `done` é nível de estado, não um pulso de um ciclo definido como contrato externo.
- A saída `ciphertext` não é qualificada por `done`; estados intermediários são visíveis.
- O relatório histórico contém Fmax, mas não substitui caracterização de latência ou intervalo de iniciação de blocos.

## 6. Fontes

- `src/vhdl/v1/simon_top_v1.vhd` — portas e registradores do datapath.
- `src/vhdl/v1/simon_ctrl.vhd` — estados, transições, contador e `done`.
- `src/vhdl/v1/tb_simon_v1.vhd` — sequência simulada e período do clock de teste.
