# Instruções para agentes

Estas instruções se aplicam a todos os agentes que trabalhem neste repositório. Instruções mais específicas em subdiretórios podem complementar este arquivo; em caso de conflito, siga a instrução aplicável mais específica sem ignorar estas regras gerais.

## Contexto e especificações

- Antes de alterar o projeto, examine a estrutura e os arquivos relevantes. Não assuma que um item descrito no enunciado já está implementado.
- Toda feature deve estar documentada nas especificações do sistema em `docs/.specs/`. Antes de implementar, crie ou atualize a especificação pertinente com objetivo, comportamento esperado, interfaces/limites relevantes e critérios de aceite verificáveis.
- Use `docs/.specs/template-spec.md` como base. Mantenha requisitos atômicos, identificadores estáveis, fontes e rastreabilidade para os testes.
- Use diagramas Mermaid para documentar fluxos, sequências, estados e interação entre módulos nas specs e em documentação de agentes quando esses processos forem descritos. Os diagramas devem refletir o comportamento atual e identificar claramente partes planejadas ou propostas.
- Separe comportamento implementado, exigências do enunciado, propostas e pendências. Não invente decisões; registre ambiguidades e evidências conflitantes em aberto.
- Ao concluir uma feature, atualize as especificações para refletir o comportamento entregue e a validação executada. A feature não está concluída enquanto a documentação correspondente estiver desatualizada.

## Implementação incremental e tratamento de erros

- Faça mudanças pequenas e coerentes. Preserve comportamento não relacionado e não reverta alterações de outros colaboradores.
- Durante o desenvolvimento, execute testes direcionados após cada mudança relevante. Depois de completar a feature, execute a regressão da feature inteira, cobrindo cada componente ou módulo afetado e a integração entre eles.
- Se um teste, build, simulação ou verificação falhar, investigue a causa, corrija incrementalmente e repita a verificação afetada. Após corrigir, execute novamente a regressão completa da feature.
- Continue até resolver os erros. Se houver bloqueio externo ou não for possível validar, não declare sucesso nem apresente o resultado como concluído: informe claramente o erro, o que foi tentado e o que falta.
- Não esconda falhas, não substitua testes por resultados presumidos e não chame uma verificação de válida sem evidência de execução e aprovação.

### Fluxo de trabalho da feature

```mermaid
flowchart TD
    A[Inspecionar contexto e requisitos] --> B[Documentar ou atualizar spec]
    B --> C[Implementar incrementalmente]
    C --> D[Testar componentes afetados]
    D --> E[Executar regressão integrada]
    E --> F{Validação aprovada?}
    F -->|Não| G[Investigar e corrigir incrementalmente]
    G --> D
    F -->|Sim| H[Atualizar specs e casos de regressão]
    H --> I[Apresentar resultado validado]
```

## Testes de regressão e critério para apresentar código

- Para cada feature, identifique os módulos e componentes alterados ou impactados e teste-os individualmente quando houver testes unitários/de componente; teste também o fluxo integrado da feature.
- Em mudanças de hardware/VHDL, use os testbenches e vetores de referência existentes quando aplicáveis. Valide o componente alterado e a integração no top-level; compare saídas com resultados de referência e valide síntese quando a mudança afetar a implementação sintetizável e a ferramenta estiver disponível.
- Reutilize os comandos e ferramentas existentes no repositório. Não invente comandos de teste; procure scripts, configuração e documentação primeiro.
- O código de uma feature só pode ser apresentado ao usuário como resultado validado depois que os testes de regressão aplicáveis tiverem passado. Não inclua blocos com código não validado na resposta final nem afirme que a feature está pronta antes disso.
- Se não houver testes automatizados aplicáveis, declare essa limitação e execute a verificação apropriada disponível (por exemplo, compilação, simulação, inspeção estática ou revisão documental). Não descreva essa verificação como teste automatizado aprovado.
- Em alterações exclusivamente documentais, valide consistência, links/referências e formatação conforme as ferramentas existentes; indique que testes de código não se aplicam.
- Ao reportar a conclusão, informe os testes/verificações executados e seus resultados. Se alguma etapa não foi executada, diga explicitamente por quê.

## Aprendizado contínuo entre features

- Reutilize os padrões, decisões e resultados de testes aprendidos em features anteriores; antes de adicionar uma nova abordagem, procure convenções e soluções existentes no repositório.
- Após cada feature, incorpore novos casos de regressão para comportamentos que devam permanecer estáveis e atualize as especificações e documentação diretamente relacionadas.
- Atualize este arquivo somente quando uma regra geral e duradoura para todos os agentes mudar. Registre detalhes específicos de uma feature nas especificações e documentação correspondentes, não em regras globais.

## Commits

- Não crie commits, faça push ou altere o histórico sem solicitação explícita do usuário.
- Quando um commit for solicitado, mantenha-o atômico e inclua somente as mudanças relacionadas ao objetivo.
- Use Conventional Commits no formato `<tipo>(<escopo opcional>): <resumo no imperativo>`. Tipos usuais: `feat`, `fix`, `test`, `docs`, `refactor`, `perf`, `build`, `ci` e `chore`.
- Mantenha o resumo conciso, específico e sem ponto final. Use o corpo para explicar motivação e impacto quando necessário; documente mudanças incompatíveis com `!` e/ou um rodapé `BREAKING CHANGE:`.
- Não inclua no commit arquivos temporários, artefatos de build ou alterações alheias. Revise o diff e o estado do repositório antes de confirmar.
- Ao criar um commit, inclua os trailers de coautoria exigidos pelo ambiente e pelas instruções aplicáveis.

## Resposta ao usuário

- Seja explícito sobre o que foi alterado, quais testes passaram e quaisquer limitações ou falhas restantes.
- Não apresente código como validado quando a regressão ainda não passou.
