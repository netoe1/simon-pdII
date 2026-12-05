# Trabalho Unificado de Projeto Digital II

**Temática:** Exploração do Espaço de Projeto de Cifras Leves em FPGA

## Sumário

1. [Apresentação](#1-apresentação)
2. [Objetivos formativos](#2-objetivos-formativos)
   - [2.1. Estudo de algoritmos criptográficos aplicáveis a IoT](#21-estudo-de-algoritmos-criptográficos-aplicáveis-a-iot)
   - [2.2. Exploração do espaço de projeto de arquiteturas de hardware](#22-exploração-do-espaço-de-projeto-de-arquiteturas-de-hardware)
   - [2.3. Método de trabalho científico e produção de conhecimento](#23-método-de-trabalho-científico-e-produção-de-conhecimento)
3. [Organização das equipes](#3-organização-das-equipes)
4. [Metodologia de trabalho — aprendizagem por investigação](#4-metodologia-de-trabalho--aprendizagem-por-investigação)
5. [Golden model e validação funcional](#5-golden-model-e-validação-funcional)
6. [Síntese e análise experimental](#6-síntese-e-análise-experimental)
7. [Entregas](#7-entregas)
8. [Critérios de avaliação](#8-critérios-de-avaliação)
9. [Desafio adicional — Arquitetura Bit-Serial](#9-desafio-adicional--arquitetura-bit-serial)
10. [Apêndice A — PRESENT-80](#apêndice-a--present-80)
11. [Apêndice B — SIMON-64/128](#apêndice-b--simon-64128)

## 1. Apresentação

Dispositivos de Internet das Coisas (IoT) estão cada vez mais presentes em sistemas de automação, monitoramento, controle e comunicação. Muitos desses dispositivos possuem recursos computacionais como memória, área de circuito e energia limitados, mas ainda assim precisam oferecer mecanismos adequados de proteção das informações processadas e transmitidas.

Nesse contexto, as chamadas cifras leves (*lightweight cryptographic algorithms*) foram desenvolvidas para atender aplicações nas quais os recursos de hardware são restritos. Entre os algoritmos representativos dessa classe encontram-se o PRESENT, uma cifra baseada em uma rede de substituição-permutação (SPN), e o SIMON, baseado em uma estrutura Feistel e caracterizado pelo uso de operações simples como AND, XOR e rotações.

Neste trabalho serão estudadas e implementadas as variantes PRESENT-80 e SIMON-64/128, ambas com blocos de dados de 64 bits. A escolha de algoritmos com estruturas internas distintas permitirá investigar não apenas a estratégia para implementação dos mesmos, mas também a influência da estrutura algorítmica sobre diferentes organizações de hardware digital.

O trabalho será desenvolvido em FPGA, utilizando o dispositivo Altera/Intel Cyclone III EP3C25F324C6 e o Quartus II 13.1, ferramentas disponíveis no laboratório da EC e compatíveis com os objetivos deste trabalho.

## 2. Objetivos formativos

O trabalho foi concebido como uma atividade integrada de aprendizagem por investigação, na qual os conceitos de projeto digital, descrição de hardware, síntese, análise de desempenho e método científico serão desenvolvidos a partir de um problema real da indústria. São objetivos específicos deste trabalho:

### 2.1. Estudo de algoritmos criptográficos aplicáveis a IoT

Os estudantes deverão estudar os princípios de funcionamento do PRESENT-80 e do SIMON-64/128, compreendendo:

- a organização geral de cada algoritmo;
- a estrutura de suas rodadas;
- as operações utilizadas;
- o processo de expansão e utilização das chaves;
- o fluxo de dados durante a cifragem;
- as características que tornam essas cifras adequadas a cenários com restrições de recursos.

O objetivo não é apenas compreender os algoritmos matematicamente, mas identificar suas características relevantes para uma implementação eficiente em hardware digital.

### 2.2. Exploração do espaço de projeto de arquiteturas de hardware

Um dos objetivos centrais do trabalho é proporcionar uma experiência prática de *Design Space Exploration* (DSE). Cada algoritmo será estudado por meio de diferentes organizações arquiteturais, permitindo investigar como diferentes graus de paralelismo alteram o custo e o desempenho da implementação. Serão consideradas quatro variantes principais de arquitetura:

**a) Arquitetura iterativa:** Uma rodada da cifra é executada por ciclo, reutilizando o mesmo hardware para processar as diferentes rodadas. Essa organização tende a privilegiar a economia de recursos, ao custo de maior número de ciclos para processar um bloco.

**b) Arquitetura parcialmente desenrolada:** Quatro rodadas são executadas por ciclo, reduzindo o número de ciclos necessários para a cifragem, mas aumentando a quantidade de lógica utilizada.

**c) Arquitetura totalmente desenrolada:** Nesta variante, todas as rodadas são espacialmente instanciadas, não havendo registradores separando as rodadas do algoritmo.

**d) Arquitetura pipeline:** Nesta variante, todas as rodadas são espacialmente instanciadas, ocorrendo a utilização de registradores entre rodadas para permitir a sobreposição do processamento de diferentes rodadas.

O objetivo do trabalho não é identificar a melhor arquitetura absoluta, mas sim em quais condições cada arquitetura é mais adequada e por quê.

Uma atenção especial deverá ser dada à distinção entre latência e *throughput*. Uma arquitetura pipeline pode apresentar uma latência elevada para produzir o primeiro resultado e, ainda assim, apresentar elevada taxa de processamento após o preenchimento do pipeline.

### 2.3. Método de trabalho científico e produção de conhecimento

O trabalho também tem como objetivo proporcionar aos estudantes uma experiência introdutória com o método científico aplicado à engenharia de hardware. Os estudantes deverão formular expectativas sobre o comportamento das arquiteturas, realizar experimentos, coletar resultados, comparar os resultados obtidos com as hipóteses formuladas e justificar tecnicamente suas conclusões. A partir disso, espera-se, ao final da disciplina, a elaboração de um artigo científico no formato da Sociedade Brasileira de Computação (SBC), utilizando os resultados consolidados do trabalho.

## 3. Organização das equipes

O trabalho deverá ser desenvolvido em equipes de três discentes, sendo que cada equipe deverá desenvolver as quatro variantes arquiteturais para o algoritmo escolhido (PRESENT-80 ou SIMON-64/128).

## 4. Metodologia de trabalho — aprendizagem por investigação

O desenvolvimento será organizado em quatro fases progressivas. Cada fase deverá conduzir os estudantes a formular perguntas, testar hipóteses, observar resultados e interpretar suas causas.

### Fase 1 — Aprender HDL e estudar o algoritmo-alvo

Antes da implementação da cifra, os estudantes deverão consolidar os fundamentos necessários de descrição de hardware em VHDL. O objetivo desta fase é garantir que os estudantes compreendam a diferença fundamental entre descrever um algoritmo em software e descrever uma estrutura de hardware capaz de executá-lo. Também abrange esta fase o estudo e entendimento do algoritmo escolhido para desenvolvimento.

As equipes devem informar os nomes dos seus membros integrantes usando a tabela disponível no endereço abaixo até 13/09. Nesta mesma tabela, cada equipe deve informar o algoritmo escolhido para desenvolvimento até 16/09 (enviar a escolha do algoritmo também por e-mail para brunoneves@unipampa.edu.br até esta data). Deve-se manter o equilíbrio entre o número de equipes que desenvolverá cada algoritmo (metade das equipes deve desenvolver o PRESENT e metade deve desenvolver o SIMON).

**Link para a tabela:**

<https://docs.google.com/spreadsheets/d/1u_O61Q6tZ9vSlm1nS_6Or1NE4cZgGUtq7DyOpE0rv2g/edit?usp=sharing>

### Fase 2 — Implementar uma rodada da cifra

Cada equipe deverá inicialmente implementar uma única rodada do algoritmo correspondente.

Antes da codificação, deverá ser produzido um diagrama RTL de planejamento, identificando:

- entradas e saídas;
- registradores;
- blocos combinacionais;
- operações realizadas;
- fluxo dos dados;
- sinais de controle relevantes.

A implementação de uma rodada deverá ser validada (por simulação) antes da construção da arquitetura completa (para qualquer variante).

### Fase 3 — Arquitetura iterativa

A arquitetura deverá utilizar a unidade de processamento (Parte Operativa) implementada na Fase 1, sendo a mesma reutilizada para as diferentes rodadas de processamento do algoritmo e controlada por uma máquina de estados finitos (FSM) e pelos mecanismos necessários para controle do número de rodadas e da utilização das chaves.

Antes da implementação em HDL, cada equipe deve desenvolver o diagrama RTL de planejamento ampliado (iniciado com base no diagrama produzido na Fase 1). A validação da arquitetura iterativa deve ocorrer por meio de simulação (usando obrigatoriamente *testbench* funcional). A equipe deverá também registrar suas expectativas sobre:

- número de ciclos;
- frequência máxima;
- utilização de recursos;
- latência;
- *throughput*.

Essas expectativas serão posteriormente comparadas aos resultados da síntese e implementação.

### Fase 4 — Exploração arquitetural

A partir dos conhecimentos obtidos na arquitetura iterativa, a turma investigará organizações com maior grau de paralelismo. Cada equipe deverá desenvolver as próximas variantes para o algoritmo escolhido e analisar como a alteração da organização espacial e temporal do hardware afeta os resultados.

Durante essa fase deverão ser investigadas questões como:

- O aumento do paralelismo reduz a latência?
- O aumento do paralelismo aumenta a área?
- O aumento da quantidade de lógica combinacional afeta a frequência máxima?
- O pipeline altera a relação entre latência e *throughput*?
- As duas cifras apresentam comportamento semelhante?
- Quais características internas de cada algoritmo ajudam a explicar as diferenças observadas?

A equipe deverá formular hipóteses antes dos experimentos e confrontá-las com os resultados obtidos.

## 5. Golden model e validação funcional

A validação funcional deverá ser estabelecida antes de qualquer análise comparativa de desempenho. Para isso, será utilizado um modelo de referência em linguagem C, fornecido nos Apêndices A (para o PRESENT) e B (para o SIMON) deste trabalho.

O modelo de referência será utilizado para gerar *golden vectors* (entradas e saídas de referência). Esses vetores serão utilizados pelo *testbench* VHDL para verificar automaticamente o comportamento da implementação de cada variante desenvolvida pela equipe.

O fluxo de validação será:

```text
modelo C → golden vectors → testbench VHDL → DUT → comparação automática
```

As equipes deverão utilizar inicialmente os vetores fornecidos e, posteriormente, poderão gerar vetores adicionais, tais como:

1. entradas com todos os bits em zero;
2. chaves com todos os bits em zero;
3. padrões alternados;
4. combinações aleatórias.

O *testbench* deverá indicar claramente se cada vetor foi aprovado ou reprovado.

## 6. Síntese e análise experimental

Todas as implementações deverão ser sintetizadas utilizando condições experimentais controladas. O fluxo de implementação utilizará a ferramenta Quartus II 13.1 com síntese para o dispositivo Cyclone III EP3C25F324C6.

Deverão ser utilizadas as seguintes métricas para avaliação comparativa das variantes:

### 6.1. Métricas de custo

- Área (Logical Elements — LEs);
- *memory bits*;
- registradores;
- potência estimada.

### 6.2. Métricas de desempenho

- frequência máxima de operação (Fmax);
- número de ciclos para completar uma cifragem;
- vazão (bytes/segundo).

### 6.3. Métricas compostas de eficiência

\[
E = \frac{Throughput}{Área \times Potência}
\]

## 7. Entregas

### 7.1. Entrega parcial

A entrega parcial ocorrerá aproximadamente 15 dias antes da entrega final (mesma data prevista no plano de ensino para a apresentação do trabalho unificado), devendo ser disponibilizados:

- código-fonte VHDL;
- *testbench*;
- arquivos necessários à simulação;
- arquivos necessários à síntese, quando aplicável;
- demais arquivos necessários para reprodução da implementação.

### 7.2. Entrega final

Na data prevista no plano de ensino para a entrega do trabalho e realização do seminário, deverão ser entregues:

- código-fonte completo (com eventuais revisões), incluindo *testbench*;
- artigo científico no formato SBC.

A equipe deverá apresentar oralmente o projeto e seus resultados no seminário previsto no plano de ensino.

## 8. Critérios de avaliação

A avaliação considerará:

| Critério | Peso |
|---|---:|
| Qualidade técnica do planejamento/diagrama RTL | 20% |
| Implementação | 20% |
| Validação | 20% |
| Análise comparativa e interpretação dos resultados | 20% |
| Qualidade da escrita do artigo | 20% |

## 9. Desafio adicional — Arquitetura Bit-Serial

As equipes que desejarem aprofundar sua investigação poderão desenvolver uma implementação com rodadas multiciclo, como atividade de desafio.

Em termos conceituais, representa uma exploração ainda mais extrema do compromisso:

**menor quantidade de hardware ↔ maior número de ciclos.**

A equipe que desenvolver com sucesso uma solução com rodadas multiciclo que atenda aos requisitos técnicos estabelecidos pelo professor receberá até 2,0 pontos adicionais na avaliação do trabalho. O desafio é opcional e não substitui nenhuma das variantes obrigatórias.

## Apêndice A — PRESENT-80

Este apêndice contém o código C de referência do algoritmo PRESENT-80, utilizando bloco de dados de 64 bits e chave de 80 bits, devendo ser utilizado para gerar os vetores de teste a serem empregados no *testbench* de validação de cada uma das variantes da arquitetura.

```c
#include <stdint.h>

// S-Box do PRESENT
extern const uint8_t SBOX[16];

/* Chave de 80 bits:
 * high = bits 79..64
 * low = bits 63..0
 */
typedef struct {
    uint16_t high;
    uint64_t low;
} present80_key_t;

/* Gera a round key da rodada atual e atualiza a chave de 80 bits para a próxima rodada.
 * round_key = 64 bits superiores da chave atual. Depois:
 * 1. Rotação de 61 bits para a esquerda;
 * 2. S-Box nos 4 bits mais significativos;
 * 3. XOR do contador da rodada nos bits 19..15.
 */
uint64_t present80_next_round_key(present80_key_t *key, int round) {
    uint64_t round_key = ((uint64_t)key->high << 48) | (key->low >> 16);
    uint16_t old_high = key->high;
    uint64_t old_low = key->low;

    key->high = (uint16_t)(old_low >> 3);
    key->low = (old_low << 61) | ((uint64_t)old_high << 45) | (old_low >> 19);
    key->high = (uint16_t)((key->high & 0x0FFF) | ((uint16_t)SBOX[key->high >> 12] << 12));
    key->low ^= ((uint64_t)(round & 0x1F) << 15);

    return round_key;
}

/* Criptografa um bloco de 64 bits usando PRESENT-80. */
uint64_t present_encrypt(uint64_t state, present80_key_t key) {
    for (int round = 1; round <= 31; round++) {
        uint64_t round_key = present80_next_round_key(&key, round);
        state ^= round_key;

        uint64_t temp_state = 0;
        for (int i = 0; i < 16; i++) {
            uint8_t nibble = (state >> (i * 4)) & 0xF;
            temp_state |= ((uint64_t)SBOX[nibble]) << (i * 4);
        }
        state = temp_state;

        temp_state = 0;
        for (int i = 0; i < 63; i++) {
            int target_pos = (16 * i) % 63;
            temp_state |= ((state >> i) & 0x1ULL) << target_pos;
        }
        temp_state |= (state & (1ULL << 63));
        state = temp_state;
    }

    // A chave já foi atualizada após a rodada 31.
    uint64_t final_key = ((uint64_t)key.high << 48) | (key.low >> 16);
    return state ^ final_key;
}
```

## Apêndice B — SIMON-64/128

Este apêndice contém o código C de referência do algoritmo SIMON-64/128, utilizando bloco de dados de 64 bits e chave de 128 bits, devendo ser utilizado para gerar os vetores de teste a serem empregados no *testbench* de validação de cada uma das variantes da arquitetura.

```c
#include <stdint.h>

// Constante do key schedule do SIMON-64/128
#define SIMON_C 0xFFFFFFFCu

// Sequência z3 do SIMON-64/128. O bit menos significativo é utilizado primeiro.
#define SIMON_Z3 0xFC2CE51207A635DBULL

/* Chave de 128 bits:
 * master_key[127:96] -> k[3]
 * master_key[95:64]  -> k[2]
 * master_key[63:32]  -> k[1]
 * master_key[31:0]   -> k[0]
 *
 * k[0] é a primeira round key utilizada pelo algoritmo.
 */
typedef struct {
    uint32_t k[4];
} simon64_128_key_t;

/* Rotação à direita de uma palavra de 32 bits. */
static uint32_t rotr32(uint32_t x, unsigned int n) {
    return (x >> n) | (x << (32 - n));
}

/* Gera a round key atual e atualiza a chave para a próxima rodada.
 * A janela corrente é:
 * k[0] = round key atual
 * k[1]
 * k[2]
 * k[3]
 *
 * Após a atualização:
 * k[0] <- k[1]
 * k[1] <- k[2]
 * k[2] <- k[3]
 * k[3] <- nova palavra
 */
uint32_t simon64_128_next_round_key(simon64_128_key_t *key, int round) {
    uint32_t round_key = key->k[0];
    uint32_t temp = rotr32(key->k[3], 3);
    uint32_t new_key = key->k[0] ^ temp ^ key->k[1] ^ rotr32(temp ^ key->k[1], 1);

    new_key ^= SIMON_C;
    new_key ^= (uint32_t)((SIMON_Z3 >> round) & 0x1ULL);

    key->k[0] = key->k[1];
    key->k[1] = key->k[2];
    key->k[2] = key->k[3];
    key->k[3] = new_key;

    return round_key;
}

/* Rotação à esquerda de uma palavra de 32 bits. */
static uint32_t rotl32(uint32_t x, unsigned int n) {
    return (x << n) | (x >> (32 - n));
}

/* Função F do SIMON-64/128. */
uint32_t simon64_128_f(uint32_t x) {
    return (rotl32(x, 1) & rotl32(x, 8)) ^ rotl32(x, 2);
}

/* Criptografa um bloco de 64 bits usando SIMON-64/128.
 * x e y representam as duas palavras de 32 bits do bloco de entrada.
 */
void simon64_128_encrypt(uint32_t *x, uint32_t *y, simon64_128_key_t key) {
    for (int round = 0; round < 44; round++) {
        uint32_t round_key = simon64_128_next_round_key(&key, round);
        uint32_t new_x = *y ^ simon64_128_f(*x) ^ round_key;
        uint32_t new_y = *x;

        *x = new_x;
        *y = new_y;
    }
}
```
