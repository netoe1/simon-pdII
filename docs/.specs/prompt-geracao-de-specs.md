# Prompt para gerar as especificações do projeto

Copie o prompt abaixo para o agente que irá produzir as especificações. Execute-o a partir da raiz deste repositório.

---

## Prompt

Atue como analista de requisitos de hardware digital e documentação técnica. Leia o repositório antes de escrever e produza especificações de sistema **concretas, rastreáveis e verificáveis**, em português, dentro de `docs/.specs/`.

### Fontes de contexto

Use, no mínimo, estas fontes:

- `docs/.specs/enunciado.md`: objetivos pedagógicos, algoritmos e variantes arquiteturais requeridas pelo trabalho, fluxo de validação, ambiente FPGA, métricas e entregas.
- `README.md`: resumo da estrutura do repositório.
- `src/vhdl/v1/simon_top_v1.vhd`, `simon_ctrl.vhd`, `simon_round.vhd` e `simon_key_step.vhd`: implementação RTL existente e suas interfaces.
- `src/kernels/simon64_128_ref.c`, `src/framework/test_vectors.h` e `src/framework/golden_vectors.c`: modelo de referência e vetores de validação.
- `src/vhdl/v1/tb_simon_v1.vhd` e `tests/simon-64-128-v1.mpf`: evidência de simulação/testbench.
- `src/vhdl/v1/simon_64_128.qsf` e os relatórios `data/simon_64_128-*.csv`: configuração e resultados de síntese existentes.

Consulte outros arquivos se forem necessários para confirmar algum comportamento. Não trate nomes de arquivos, comentários ou documentação como prova suficiente quando o RTL ou os testes mostrarem outra coisa.

### Contexto confirmado até aqui

- O projeto implementa o **SIMON-64/128**, com bloco de 64 bits, chave de 128 bits, palavras de 32 bits e 44 rodadas. A descrição de referência e o RTL devem ser consultados para confirmar convenções de bits e ordem das palavras.
- A variante RTL presente é `v1`, iterativa: uma rodada por ciclo, com registradores de dados/chave no top-level, lógica de rodada e expansão de chave combinacional e controle por FSM.
- A interface do top-level tem `clk`, `rst`, `start`, `key_we`, `key_addr`, `key_in`, `plaintext`, `ciphertext` e `done`. Documente a semântica exata somente após confirmá-la no RTL.
- O testbench existente verifica reset e o vetor oficial `SIMON64_128_OFFICIAL`; o cabeçalho de vetores também contém casos adicionais. Diferencie vetores definidos de vetores efetivamente exercitados pelo testbench.
- O modelo C de referência implementa SIMON-64/128. O cabeçalho de vetores inclui vetores PRESENT, mas não conclua que exista uma implementação PRESENT no projeto sem localizar e verificar o código correspondente.
- O enunciado descreve quatro arquiteturas (iterativa, parcialmente desenrolada em quatro rodadas, totalmente desenrolada e pipeline) e cita PRESENT-80 ou SIMON-64/128 como algoritmos possíveis. Isso é escopo do trabalho acadêmico, não evidência de que todas as versões estejam implementadas neste repositório.
- A configuração Quartus existente aponta Cyclone III EP3C25F324C6 e Quartus II 13.0 SP1; o enunciado menciona Quartus II 13.1. Registre a divergência como ponto a confirmar, sem resolvê-la por suposição.
- Os relatórios existentes são uma medição de referência da implementação atual, não metas normativas. Preserve o contexto e as condições de cada métrica; não transforme resultados observados em requisitos de desempenho.

Esses itens são pistas de navegação, não substituem a inspeção dos arquivos. Corrija ou detalhe o contexto nos documentos caso a inspeção encontre evidências diferentes.

### Escopo dos documentos a criar

Crie estes arquivos, sem alterar `enunciado.md` nem código-fonte:

1. `docs/.specs/01-escopo-e-contexto.md`
   - propósito, usuários/atores, limites do sistema e glossário;
   - estado atual do repositório versus escopo acadêmico completo;
   - itens implementados, planejados no enunciado e ainda não comprovados;
   - fontes e decisões em aberto.
2. `docs/.specs/02-requisitos-funcionais.md`
   - requisitos numerados e atômicos para interface, carregamento/uso da chave, início da operação, processamento, conclusão e reset, apenas quando sustentados pelas fontes;
   - requisitos de algoritmo/arquitetura separados por estado (implementado, requerido pelo enunciado ou pendente);
   - comportamentos não determinados descritos como questões em aberto, nunca como decisões inventadas.
3. `docs/.specs/03-interfaces-e-temporizacao.md`
   - tabela de portas com direção, largura, significado e condições de uso;
   - sequência temporal de operações de carga, início, processamento e indicação de conclusão;
   - latência em ciclos e regras de handshake somente se puderem ser derivadas sem ambiguidade do RTL/testbench; declarar pressupostos e dúvidas restantes.
4. `docs/.specs/04-verificacao-e-criterios-de-aceite.md`
   - critérios reproduzíveis para reset, vetor oficial, vetores adicionais, comportamento de controle e comparação com o modelo C;
   - distinguir testes atuais de testes necessários para cobrir requisitos;
   - para cada requisito verificável, indicar método (simulação, inspeção RTL ou síntese), estímulo e resultado esperado.
5. `docs/.specs/05-arquiteturas-e-metricas.md`
   - especificar as variantes do enunciado sem sugerir que já existem no código;
   - critérios para distinguir latência de throughput, método de comparação controlada e unidades/métricas de área, memória, registradores, potência, Fmax, ciclos e vazão;
   - identificar resultados existentes como baseline com ferramenta/dispositivo e limitações declaradas nos relatórios;
   - registrar inconsistências entre fontes como pendências.
6. `docs/.specs/06-processo-entregas-e-avaliacao.md`
   - documentar fases de trabalho, organização das equipes, entregas parcial/final, critérios e pesos de avaliação e o desafio opcional bit-serial;
   - diferenciar regras do trabalho acadêmico de funcionalidades implementadas no hardware;
   - registrar datas e condições que dependam do plano de ensino ou de decisão do professor como pendências.

### Regras de qualidade

- Não implemente funcionalidades nem modifique arquivos fora dos seis documentos acima.
- Use `docs/.specs/template-spec.md` como estrutura inicial, adaptando e removendo seções não aplicáveis sem descartar ambiguidades relevantes.
- Use diagramas Mermaid cercados por crases para representar fluxos, estados, sequências e relações entre módulos quando isso ajudar a explicar o sistema, a validação ou as fases do trabalho. Inclua pelo menos um diagrama nos documentos que descrevem processos ou fluxos; os diagramas devem distinguir comportamento existente de comportamento planejado.
- Use identificadores estáveis: `RF-...` para comportamento funcional implementado, `RNF-...` para restrições não funcionais confirmadas, `VER-...` para verificações, `GAP-...` para itens do enunciado ausentes no sistema e `PROC-...` para regras do processo acadêmico. Não classifique lacunas como funcionalidades implementadas.
- Cada requisito deve incluir: descrição normativa, justificativa/fonte e critério de verificação objetivo. Use “deve” apenas para obrigação confirmada; marque explicitamente requisitos propostos/pendentes.
- Inclua rastreabilidade entre requisito, origem (arquivo/seção/símbolo) e teste ou método de verificação. Use caminhos relativos à raiz.
- Separe fatos observados, requisitos do enunciado, propostas e questões em aberto. Não converta objetivo pedagógico em comportamento do hardware.
- Não invente protocolos de `start`/`done`, tempos máximos, limites de área/potência/Fmax, cobertura, tolerâncias ou suporte a algoritmos/arquiteturas não comprovados.
- Para ambiguidades ou conflitos, descreva as evidências de cada lado e formule uma pergunta objetiva para decisão. Não escolha silenciosamente uma interpretação.
- Use tabelas quando facilitarem revisão e critérios mensuráveis quando a evidência permitir.
- Não replique o enunciado inteiro nem copie grandes trechos de código. Faça referências concisas às fontes.
- Antes de encerrar, confira que os seis arquivos foram criados em `docs/.specs/`, que os IDs são únicos e que cada afirmação normativa tem fonte e verificação ou está claramente marcada como proposta/pendência.

---
