# Processo, entregas e avaliação do trabalho

| Campo | Valor |
|---|---|
| Status | Requisitos acadêmicos transcritos do enunciado; execução das equipes não auditada |
| Versão | 1.0 |
| Atualizado em | 2026-12-05 |
| Escopo | Organização, fases, entregas, avaliação e desafio adicional |

## 1. Natureza desta especificação

Este documento formaliza as regras acadêmicas de `docs/.specs/enunciado.md`. Elas não são funcionalidades do hardware nem prova de que uma fase ou entrega já tenha sido concluída neste repositório.

## 2. Organização e algoritmo

| ID | Estado | Regra acadêmica | Fonte |
|---|---|---|---|
| PROC-001 | Requerido pelo enunciado | Cada equipe deve ser formada por três discentes. | Seção 3 |
| PROC-002 | Requerido pelo enunciado | Cada equipe deve escolher PRESENT-80 ou SIMON-64/128 para desenvolver. | Seções 1 e 3 |
| PROC-003 | Requerido pelo enunciado | A distribuição das equipes entre PRESENT e SIMON deve buscar metade das equipes em cada algoritmo. | Fase 1, seção 4 |

As datas de comunicação dos integrantes e escolha do algoritmo aparecem como 13/09 e 16/09 no enunciado, mas sem ano; dependem do calendário da disciplina e não são tratadas como datas vigentes nesta especificação.

## 3. Fases do trabalho

```mermaid
flowchart TD
    F1[Fase 1: consolidar HDL e estudar algoritmo] --> F2[Fase 2: planejar e simular uma rodada]
    F2 --> Gate2{Rodada validada?}
    Gate2 -->|Não| F2
    Gate2 -->|Sim| F3[Fase 3: implementar arquitetura iterativa]
    F3 --> Gate3{Iterativa validada?}
    Gate3 -->|Não| F3
    Gate3 -->|Sim| F4[Fase 4: explorar arquiteturas paralelas]
    F4 --> Gate4{Hipóteses e resultados analisados?}
    Gate4 -->|Não| F4
    Gate4 -->|Sim| Entrega[Consolidar resultados e produzir artigo SBC]
```

| Fase | Atividade exigida | Evidência/critério previsto no enunciado |
|---|---|---|
| 1 — HDL e algoritmo-alvo | Consolidar fundamentos de VHDL e estudar o algoritmo escolhido, compreendendo a diferença entre descrição de algoritmo e estrutura de hardware. | Equipe e algoritmo informados conforme orientações do enunciado. |
| 2 — Uma rodada | Antes de codificar, elaborar diagrama RTL com entradas/saídas, registradores, lógica combinacional, operações, fluxo e sinais de controle; simular uma rodada antes de construir variantes completas. | Diagrama RTL planejado e simulação funcional da rodada. |
| 3 — Iterativa | Reutilizar a unidade de processamento, controlada por FSM e mecanismos de contagem/uso de chave; ampliar o diagrama RTL; validar com testbench funcional; registrar expectativas de ciclos, Fmax, recursos, latência e throughput. | Simulação funcional e expectativas documentadas para posterior comparação. |
| 4 — Exploração | Desenvolver variantes arquiteturais para o algoritmo escolhido; formular hipóteses e analisar efeitos de paralelismo, área, lógica combinacional, Fmax, latência e throughput. | Experimentos controlados, resultados e interpretação técnica. |

## 4. Entregas

| Entrega | Conteúdo exigido | Observação |
|---|---|---|
| Parcial | Código VHDL, testbench, arquivos de simulação, arquivos de síntese quando aplicável e demais itens necessários para reproduzir a implementação. | Aproximadamente 15 dias antes da entrega final; a data exata depende do plano de ensino. |
| Final | Código-fonte completo revisado, incluindo testbench, e artigo científico no formato SBC. | Apresentação oral no seminário previsto no plano de ensino. |

## 5. Critérios e pesos

| Critério | Peso |
|---|---:|
| Qualidade técnica do planejamento/diagrama RTL | 20% |
| Implementação | 20% |
| Validação | 20% |
| Análise comparativa e interpretação dos resultados | 20% |
| Qualidade da escrita do artigo | 20% |

## 6. Desafio adicional

O enunciado permite desenvolver arquitetura bit-serial/multiciclo como atividade opcional. A equipe que obtiver sucesso e atender aos requisitos técnicos definidos pelo professor poderá receber até 2,0 pontos adicionais. O desafio não substitui nenhuma variante obrigatória. Os requisitos técnicos adicionais não estão especificados no repositório e devem ser fornecidos pelo professor.

## 7. Relação com o desenvolvimento observado

- O repositório contém RTL iterativa SIMON-64/128, testbench e relatórios históricos, mas não evidencia composição de equipes, entregas acadêmicas ou artigo.
- As arquiteturas previstas na fase 4 e o desafio bit-serial não foram encontrados como implementações RTL.
- O testbench presente demonstra um vetor oficial de integração, não comprova sozinho os critérios completos de validação e análise experimental do trabalho.

## 8. Pendências de calendário e decisão

| ID | Questão | Evidência | Ação necessária |
|---|---|---|---|
| DEC-101 | Qual é o ano e calendário aplicável às datas 13/09 e 16/09? | Datas no enunciado sem ano. | Confirmar com o plano de ensino/professor. |
| DEC-102 | Qual é a data exata das entregas e do seminário? | Enunciado remete ao plano de ensino. | Consultar o plano de ensino vigente. |
| DEC-103 | Quais requisitos técnicos qualificam o desafio bit-serial para pontuação adicional? | O enunciado atribui a definição ao professor. | Registrar os critérios quando forem divulgados. |
