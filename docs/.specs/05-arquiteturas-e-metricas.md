# Arquiteturas e métricas

| Campo | Valor |
|---|---|
| Status | Baseline e escopo acadêmico separados |
| Versão | 1.0 |
| Atualizado em | 2026-12-05 |
| Escopo | SIMON-64/128 v1, arquiteturas do enunciado e dados históricos |

## 1. Variantes descritas no enunciado

```mermaid
flowchart TD
    Base[Algoritmo escolhido: PRESENT-80 ou SIMON-64/128] --> Iter[Iterativa: 1 rodada por ciclo]
    Base --> Partial[Parcialmente desenrolada: 4 rodadas por ciclo]
    Base --> Full[Totalmente desenrolada: rodadas em lógica combinacional]
    Base --> Pipe[Pipeline: rodadas espaciais com registradores entre estágios]
    Iter --> Compare[Validar funcionalidade e medir área/desempenho]
    Partial --> Compare
    Full --> Compare
    Pipe --> Compare
    Compare --> Analyze[Comparar sob condições experimentais controladas]
    Optional[Desafio opcional: bit-serial/multiciclo] -. não substitui variantes obrigatórias .-> Compare
```

| Variante | Definição no enunciado | Situação encontrada |
|---|---|---|
| Iterativa | Uma rodada executada por ciclo, reutilizando o mesmo hardware. | Implementada para SIMON-64/128 em `src/vhdl/v1/`. |
| Parcialmente desenrolada | Quatro rodadas por ciclo. | Nenhum RTL correspondente encontrado. |
| Totalmente desenrolada | Todas as rodadas instanciadas espacialmente, sem registradores separando rodadas. | Nenhum RTL correspondente encontrado. |
| Pipeline | Rodadas espacialmente instanciadas e registradores entre rodadas para sobrepor blocos. | Implementada em `src/vhdl/v4/` como `simon_top_v4`; usa 44 etapas combinacionais pipelineadas. |
| Bit-serial/multiciclo | Desafio adicional opcional, sujeito a requisitos técnicos definidos pelo professor. | Nenhum RTL correspondente encontrado. |

O enunciado permite selecionar PRESENT-80 ou SIMON-64/128 por equipe; o repositório implementa apenas SIMON-64/128. A existência de vetores PRESENT não prova uma implementação PRESENT.

## 2. Baseline arquitetural atual

O top-level `simon_top_v1` instancia a FSM `simon_ctrl`, a unidade combinacional `simon_round`, o passo combinacional `simon_key_step` e registradores de dados/chave. A FSM mantém uma rodada por ciclo de cálculo; o reset e a carga inicial ocorrem no estado `INICIO`. A interface e a sequência estão detalhadas em `03-interfaces-e-temporizacao.md`.

## 3. Métricas do enunciado

| Classe | Métrica | Unidade/definição a registrar |
|---|---|---|
| Custo | Área (Logical Elements) | LE usados e total disponível no dispositivo. |
| Custo | Memória | Bits de memória e blocos de memória usados. |
| Custo | Registradores | Total e, se reportado, registros dedicados/I/O. |
| Custo | Potência estimada | mW, com condições, atividade/toggle rates e confiança do modelo. |
| Desempenho | Fmax | MHz, incluindo modelo/canto, restrições e clock analisado. |
| Desempenho | Ciclos | Ciclos de cálculo por bloco e convenção de inclusão de carga/controle. |
| Desempenho | Vazão | Bytes/s, calculada com frequência e intervalo de iniciação medido/definido. |
| Eficiência composta | `E = Throughput / (Área × Potência)` | Fórmula do enunciado; normalização/unidades da área e da potência não são definidas no enunciado e precisam ser fixadas antes de comparar valores. |

Latência (tempo/ciclos até a primeira saída) não é sinônimo de throughput (blocos ou bytes por unidade de tempo após o regime definido). Para pipeline, registre preenchimento/latência e intervalo de iniciação separadamente. Para qualquer variante, use os mesmos critérios de clock, dispositivo, ferramenta e processo experimental.

## 4. Relatórios de síntese existentes

| Métrica observada | Resultado versionado | Contexto e limitação |
|---|---:|---|
| Dispositivo | Cyclone III EP3C25F324C6 | `src/vhdl/v1/simon_64_128.qsf` e relatórios. |
| Ferramenta indicada | Quartus II 13.0 SP1 / 13.0.1 Build 232 | O enunciado pede 13.1; divergência a resolver antes de novas medições. |
| Logic elements | 313 / 24.624 (1%) | Relatório Fitter de `data/simon_64_128-Resource Usage Summary.csv`. |
| Registradores | 201 / 25.629 (<1%) | Registradores dedicados: 201; não confundir com 35 LEs classificados “register only”. |
| Block memory bits | 0 / 608.256 | Mesmo relatório de recursos. |
| I/O pins | 167 / 216 (77%) | Valor reportado, apesar de a configuração marcar vários pinos como virtuais. |
| Fmax | 338,87 MHz | Canto/modelo slow, 1200 mV, 85 °C. |
| Restricted Fmax | 250,0 MHz | Nota do relatório: limite devido ao período mínimo/restrição de taxa máxima de toggle de I/O; não é a mesma métrica que Fmax irrestrito. |
| Potência térmica total | 106,61 mW | `data/simon_64_128-Summary.csv`, PowerPlay bem-sucedido em 27/11/2026. |
| Potência dinâmica / estática | 0,00 mW / 81,12 mW | O mesmo relatório; confiança explicitamente baixa por dados insuficientes de atividade de toggle. Potência de I/O: 25,48 mW. |

Esses números são resultados históricos do baseline, não metas, limites de aceite ou comparação entre arquiteturas. Quartus não estava disponível para reproduzir síntese nesta revisão.

## 5. Plano de comparação

Para cada variante implementada:

1. Validar funcionalidade antes de medir desempenho, comparando o DUT com vetores gerados pelo modelo de referência.
2. Registrar ferramenta/versão, dispositivo, opções de síntese, corner/temperatura/tensão e condições de atividade de potência.
3. Registrar área, memória, registradores e potência como métricas de custo; Fmax, ciclos, latência e intervalo de iniciação como métricas de desempenho.
4. Calcular throughput apenas a partir de uma definição explícita de blocos por intervalo de iniciação e da frequência efetivamente usada; não inferir throughput diretamente de Fmax sem esses dados.
5. Registrar hipóteses antes de cada experimento e comparar os resultados com essas hipóteses, conforme o método do enunciado.

## 6. Pendências

- Resolver a versão de Quartus a usar: o enunciado cita 13.1; configuração e relatórios citam 13.0 SP1/13.0.1.
- Definir o cálculo/unidades da eficiência composta `E`.
- Definir condições reproduzíveis para estimativa de potência; o baseline atual tem confiança baixa.
- Não há resultados de síntese para variantes parcialmente desenrolada, totalmente desenrolada, pipeline ou bit-serial no repositório.
- Não há medição versionada de ciclos, latência, throughput ou comparação entre arquiteturas.
