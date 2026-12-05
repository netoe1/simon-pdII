# [Título da especificação]

| Campo | Valor |
|---|---|
| Status | [Rascunho / Em revisão / Aprovado] |
| Versão | [X.Y] |
| Atualizado em | [AAAA-MM-DD] |
| Responsável | [nome/equipe] |
| Escopo | [sistema, variante ou tópico coberto] |

> Instruções: substitua os campos entre colchetes e remova estas instruções. Adapte as seções ao propósito do documento; não mantenha seções sem conteúdo relevante. Não transforme exemplos ou campos em requisitos sem evidência ou decisão registrada.

## 1. Propósito

[Explique o que esta especificação define e quem deve utilizá-la.]

## 2. Escopo e contexto

### 2.1 Incluído

- [Comportamento, variante ou artefato coberto.]

### 2.2 Fora de escopo

- [O que este documento não especifica.]

### 2.3 Estado das capacidades

| Capacidade | Estado | Evidência | Observações |
|---|---|---|---|
| [Capacidade] | [Implementada / Requerida pelo enunciado / Proposta / Não confirmada] | [Caminho e seção, símbolo ou teste] | [Limitações ou divergências] |

## 3. Termos e referências

### 3.1 Termos

| Termo | Definição |
|---|---|
| [Termo] | [Definição neste projeto] |

### 3.2 Fontes

- `[caminho relativo]` — [seção, entidade ou informação utilizada].

## 4. Requisitos

Use um identificador estável por requisito. Registre fatos observados separadamente de obrigações. Requisitos propostos ou pendentes não são obrigações aprovadas.

| ID | Estado | Requisito / fato | Fonte e justificativa | Critério de verificação |
|---|---|---|---|---|
| [RF-001 / RNF-001 / GAP-001 / PROC-001] | [Confirmado / Proposto / Pendente / Observado] | [Uma obrigação atômica ou fato objetivo] | [`arquivo`: seção/símbolo] | [Estímulo, método e resultado esperado] |

### 4.1 Regras e limitações

- [Regra confirmada, com fonte.]

## 5. Interface e temporização

Preencha esta seção quando a especificação tratar de uma interface. Não infira handshake ou requisitos temporais apenas a partir do nome de um sinal.

| Sinal | Direção | Largura | Significado | Condições de uso / estado |
|---|---|---:|---|---|
| [nome] | [Entrada/Saída] | [bits] | [descrição] | [evidência confirmada ou pendência] |

### 5.1 Sequência de operação

1. [Etapa, evento ou estado confirmado.]
2. [Etapa seguinte.]

### 5.2 Temporização

| Medida / regra | Valor ou definição | Evidência / método de medição | Status |
|---|---|---|---|
| [Ex.: ciclos até conclusão] | [valor, fórmula ou “a determinar”] | [fonte/teste] | [Confirmado / Pendente] |

### 5.3 Fluxos em Mermaid

Quando o documento descrever fluxo, sequência, estados ou interação entre módulos, inclua um diagrama Mermaid cercado por crases e confirme que ele representa o comportamento observado. Identifique explicitamente no diagrama qualquer comportamento futuro ou proposto.

```mermaid
flowchart TD
    Inicio([Início]) --> Etapa[Etapa confirmada]
    Etapa --> Decisao{Condição}
    Decisao -->|Sim| Fim([Fim])
    Decisao -->|Não| Etapa
```

## 6. Verificação e critérios de aceite

| ID de verificação | Requisito(s) relacionado(s) | Tipo | Preparação / estímulo | Resultado esperado | Status atual |
|---|---|---|---|---|---|
| [VER-001] | [RF-001] | [Simulação / Inspeção RTL / Síntese] | [Passos reproduzíveis] | [Resultado observável e objetivo] | [Existente / Necessário / Pendente] |

### 6.1 Vetores e dados de referência

| Vetor/caso | Origem | Entrada | Resultado esperado | Já exercitado? |
|---|---|---|---|---|
| [nome] | [`arquivo`] | [valores ou referência] | [valor/condição] | [Sim/Não/Não confirmado] |

## 7. Arquitetura e métricas

Use quando aplicável. Identifique separadamente arquiteturas implementadas e arquiteturas descritas como objetivo ou proposta.

| Variante | Organização | Estado | Fonte |
|---|---|---|---|
| [Nome] | [Rodadas/ciclos, registradores entre estágios etc.] | [Implementada / Requerida / Proposta / Não confirmada] | [`arquivo`: seção/símbolo] |

| Métrica | Definição e unidade | Condições de medição | Resultado observado / meta aprovada |
|---|---|---|---|
| [Área, registradores, memória, potência, Fmax, ciclos, throughput] | [Definição/unidade] | [Ferramenta, dispositivo, condições] | [Valor com origem ou “não definido”] |

Não trate um resultado observado como limite ou meta normativa sem decisão explícita. Diferencie latência (tempo até o primeiro resultado) de throughput (taxa após o regime de operação definido).

## 8. Decisões em aberto e divergências

| ID | Questão / divergência | Evidências | Decisão necessária | Responsável / prazo |
|---|---|---|---|---|
| [DEC-001] | [Pergunta objetiva] | [`arquivo A` versus `arquivo B`] | [O que precisa ser decidido] | [Responsável / data ou “não definido”] |

## 9. Rastreabilidade

| Requisito/fato | Origem | Verificação ou decisão relacionada |
|---|---|---|
| [RF-001 / OBS-001] | [`caminho`: seção/símbolo] | [VER-001 / DEC-001] |

## 10. Histórico de alterações

| Versão | Data | Alteração | Autor |
|---|---|---|---|
| [X.Y] | [AAAA-MM-DD] | [Resumo] | [nome/equipe] |
