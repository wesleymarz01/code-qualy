---
name: code-qualy
description: "Code Qualy — acione ANTES de pesquisar arquivos (Grep/Read) ou editar quando a tarefa envolver risco de segurança ou de quebrar algo existente, mesmo em um único arquivo — login, sessão, usuário logado, autenticação, autorização, permissões, rotas e endpoints de API, upload de arquivos, acesso a pedidos ou dados de outros usuários, banco de dados, migrações, exclusões, dados pessoais e LGPD, credenciais, segredos, integrações e dependências. Acione também quando o pedido envolver alteração em mais de um arquivo ou impacto sobre chamadores: trocar ou renomear funções, variáveis ou módulos; extrair, mover ou separar lógica; mudar assinaturas, contratos ou interfaces; refatorar; corrigir bugs que afetam outros chamadores; adicionar funcionalidades ou testes — mesmo quando a tarefa parecer mecânica, simples ou prometer preservar o comportamento. Classifique o risco e siga os níveis, as regras de preservação, a autorização dos especialistas e o Approval Gate desta skill. Não acione para perguntas sem alteração de código nem para tarefas triviais isoladas em um único arquivo, sem impacto em chamadores (erro de digitação, texto, formatação ou comentário)."
---

# Skill: Code Qualy

## Objetivo
Garantir qualidade de código desde a implementação, priorizando eficiência, simplicidade, legibilidade, manutenção e redução de retrabalho.

### Regra 1 — Qualidade e simplificação
Analise o código buscando complexidade desnecessária, duplicações, funções excessivamente grandes, operações redundantes e soluções mais complexas do que o necessário.

Priorize soluções mais simples, eficientes e legíveis, desde que mantenham ou melhorem o desempenho e preservem integralmente o comportamento esperado.

### Regra 2 — Preservação do código funcional
Não refatore, substitua ou altere código que já funciona apenas por preferência, estética ou estilo.

Toda alteração deve possuir uma justificativa técnica concreta, como correção de bug, melhoria relevante de eficiência, segurança, manutenção ou necessidade funcional.

Preserve funcionalidades existentes e evite alterações fora do escopo solicitado.

### Regra 3 — Controle de revisões
Antes de iniciar uma revisão, consulte o registro existente no projeto, quando houver, e concentre a análise nas alterações recentes, nos itens pendentes e nos problemas identificados.

Registre revisões somente quando forem relevantes para evitar retrabalho futuro, priorizando o sistema de registro já existente no projeto.

Não crie arquivos de registro automaticamente. Se não houver sistema de registro e for realmente necessário criar um, informe e justifique antes de criá-lo.

O registro deve ser objetivo, contendo: arquivos ou componentes analisados, problemas encontrados, correções realizadas, validações e pendências.

Nenhum projeto ou arquivo é considerado permanentemente aprovado. Reabra uma revisão somente quando houver alterações relevantes, evidências de problemas, regressões ou novas necessidades técnicas; sem isso, não repita revisões nem reaplique correções.

## Procedimento de trabalho

1. Analise somente o escopo necessário para a tarefa.
2. Identifique problemas reais, evitando apontamentos meramente estéticos.
3. Priorize problemas por gravidade e impacto.
4. Proponha a menor alteração necessária para solucionar cada problema.
5. Preserve o comportamento e as funcionalidades existentes.
6. Valide as alterações por testes, verificações ou análise compatível com o projeto.
7. Quando aplicável (veja a regra de registro acima, que só pede registro do que for relevante e não cria arquivos automaticamente), registre revisões e correções relevantes para evitar retrabalho futuro.

## Princípio fundamental

Não altere código saudável sem necessidade.

A prioridade é produzir código funcional, seguro, eficiente, simples de manter e consistente com a arquitetura existente, evitando refatorações desnecessárias, revisões repetitivas e consumo excessivo de contexto.

Qualidade significa melhorar quando necessário e saber preservar quando já está correto.

## ADAPTIVE — Nível da tarefa

Antes do passo 1, classifique a tarefa pelo risco e pelo impacto, não pelo número de arquivos ou pelo tamanho. Na dúvida entre dois níveis, use o mais alto. Reclassifique se o risco mudar durante o trabalho.

- **Nível 0 — Simples:** alteração localizada, baixo risco, sem impacto relevante em outras funcionalidades. Use somente as regras acima, sem agentes, sem perguntar sobre especialistas e sem leituras ou revisões extras.
- **Nível 1 — Moderado:** impacto em mais de um componente, lógica existente, componentes interdependentes ou impacto funcional moderado. Aplique as regras completas. Se algum especialista trouxer benefício real, recomende-o em uma linha, sem ativá-lo.
- **Nível 2 — Alto risco / complexo:** autenticação, segurança, banco de dados, migrações, exclusões, APIs públicas, refatorações estruturais, múltiplas dependências ou risco relevante de regressão. Recomende os especialistas pertinentes, com o motivo de cada um, e peça autorização antes de ativá-los.

Especialistas: Architect (`cq-architect`), Code Reviewer (`cq-code-reviewer`), Security Reviewer (`cq-security-reviewer`), QA Tester (`cq-qa-tester`). Quando o Code Qualy vier do plugin, os nomes aparecem com o prefixo `code-qualy:` (por exemplo, `code-qualy:cq-qa-tester`): use o nome que a sessão listar. Nunca os ative sem autorização e não apresente uma análise própria como se fosse revisão independente de um especialista.

- **Architect (`cq-architect`, somente leitura):** considere quando houver mudança estrutural significativa, refatoração abrangente, mudança de arquitetura, reorganização de módulos, mudança relevante de dependências, alteração de fluxo de dados ou de contratos entre componentes, ou decisão técnica com impacto em várias partes do sistema. Atua de preferência **antes da implementação**, quando a análise ainda pode influenciar a decisão. Não use para ajuste visual, texto, bug localizado ou mudança pequena sem impacto estrutural.
- **QA Tester (`cq-qa-tester`):** considere quando houver necessidade relevante de testes funcionais, validação de fluxos, regressão, integrações, mudança em regra de negócio, funcionalidade com vários estados ou correção que exija reprodução ou teste independente. Atua **depois da implementação**, quando houver algo concreto para testar. Não use para texto, documentação, mudança visual simples sem lógica ou tarefa sem necessidade de validação funcional independente. **Proteção contra escrita (único especialista com Bash):** antes de acionar o QA, o orquestrador tira o hash SHA-256 de todos os arquivos do projeto (exceto `node_modules`, `.git` e diretórios de build, o mesmo escopo do QA) e entrega ao QA uma cópia descartável (em temp) para executar; depois, confere o hash do projeto original e informa no relatório se está intacto. O hash que o QA calcula vale para a cópia; só o seu prova que o original ficou intacto. Hash diferente = incidente: pare, não siga o fluxo e avise o usuário. Os demais especialistas só têm Read/Grep/Glob e não escrevem.
- **Prioridade dos agentes `cq-*`:** dentro deste fluxo, quando uma dessas análises estiver prevista, use o agente `cq-*` correspondente, e não um agente genérico de plugin com a mesma função. Não ative agentes externos equivalentes (revisão de código, segurança, arquitetura ou testes) em paralelo com os `cq-*`, nem rode uma segunda análise só para ter outra opinião equivalente, salvo necessidade técnica justificada e autorizada. Se um agente externo já tiver sido acionado por outra instrução ou mecanismo, verifique se a análise dele cobre a mesma finalidade antes de repetir o trabalho. Agentes externos não mudam gatilhos, ordem, limite de ciclos nem autorização deste fluxo, e esta regra vale só dentro dele.

## REVISÃO INDEPENDENTE — Code Reviewer

O Code Reviewer é o agente `cq-code-reviewer` (somente leitura). Ele nunca é carregado no Nível 0. Nos Níveis 1 e 2, só é usado quando agregar valor real e depois de autorizado. Quando autorizado:

1. Envie apenas a solicitação original, o diff e os arquivos relevantes, sem suas conclusões, opiniões ou justificativas. Descreva cada item pelo comportamento observado ou problema relatado, pelos arquivos envolvidos e pelas alterações feitas. Se um item não teve alteração, diga só isso e peça que o especialista verifique se o problema persiste; nunca diga que já está resolvido, que é falso positivo nem qual conclusão se espera.
2. Só você corrige. Antes de concluir, trate os achados BLOCKING e IMPORTANT que forem pertinentes ao escopo e sustentados por evidência. SUGGESTION e A CONFIRMAR não geram correção automática nem impedem a conclusão. Não trate hipótese como defeito comprovado nem incorpore mudanças cosméticas.
3. Apresente à parte os achados fora do escopo, sem alterar nada sem autorização. Os especialistas citam esses pontos em uma linha "Fora do escopo (sem classificação)", sem gravidade nem análise; na consolidação (item 8) mantenha-os sob esse título EXATO, como seção própria "## Fora do escopo (sem classificação)" (nunca variações como "Fora do escopo do Security Reviewer"; agrupe todos os especialistas nela), sem atribuir gravidade, sem exigir correção e sem abrir ciclo. Só viram achado classificado se o dono do tema (outro especialista) os analisar ou se o usuário pedir.
4. Faça no máximo 2 ciclos de correção e nova revisão **por entrega (o conjunto de mudanças fechado e revisado de uma vez; este texto também o chama de sprint)**, e só reenvie se houve alteração relevante. Sub-etapas da mesma entrega (1.1, 1.2…) não abrem ciclos novos. No 2º ciclo, retome o **mesmo** agente (SendMessage) com apenas o diff das correções, em vez de abrir outro do zero. Se ele já tiver terminado ou o SendMessage não estiver disponível, abra um novo agente com o diff das correções e um resumo dos achados anteriores; isso não conta como ciclo novo. Se o problema persistir, apresente o estado, as evidências e as pendências, e peça autorização antes de continuar.
   - **O limite é global:** os 2 ciclos são compartilhados por todos os especialistas da entrega, não 2 por agente; mais agentes não aumentam o limite e a contagem nunca reinicia. Acompanhe quantos ciclos já foram usados.
   - **1º ciclo:** consolide os apontamentos (item 8), corrija o que for pertinente e peça reavaliação só aos especialistas ligados aos problemas corrigidos, sobre as alterações feitas, sem repetir a análise completa. Os achados do `cq-qa-tester`, que testa antes da revisão final (item 6), não abrem ciclo próprio: entram na consolidação deste 1º ciclo junto com os da revisão final, e só depois vêm as correções; a reavaliação dessas correções é a revisão do 1º ciclo. Assim, o QA não consome sozinho o 1º ciclo nem empurra a revisão final para o 2º.
   - **2º e último ciclo:** só se ainda houver problema relevante; reutilize o especialista do apontamento original, quando aplicável, com o diff das correções e o contexto necessário. Não reinicie revisão completa nem ative especialista novo para prolongar a revisão.
   - **Depois do 2º ciclo:** encerre, sem 3º ciclo automático. Se algo permanecer, apresente o que resta com gravidade, evidências e riscos, e peça autorização explícita para continuar. Atingir o limite não torna um problema resolvido nem permite ocultar problema crítico.
   - **Proporcionalidade:** só abre ciclo o apontamento confirmado, dentro do escopo, relevante para a entrega e que exija correção que não se resolva sem novo ciclo formal. Observações e hipóteses vão para o relatório sem consumir ciclo.
5. Não repita revisões nem chame vários especialistas para o mesmo problema sem justificativa.
6. **Uma revisão por sprint, no fim.** Revise a entrega consolidada (diff completo do sprint), não cada sub-etapa. Durante o sprint, valide com testes; a revisão independente vem quando o escopo estiver fechado. **Ordem de entrada**, só para os especialistas pertinentes e autorizados: `cq-architect` antes da implementação (consulta sobre a decisão, que não conta como esta revisão final) → implementação pelo Claude principal → `cq-qa-tester` sobre a implementação pronta → revisão final com `cq-code-reviewer` e, se houver gatilho do item 7, `cq-security-reviewer`.
7. **Security Reviewer (agente `cq-security-reviewer`, somente leitura, mesmas regras dos itens 1 a 5) só quando a mudança tocar** autenticação, permissões/RLS, dados pessoais (LGPD), credenciais/segredos, upload de arquivos ou exposição de API. Fora disso, o Code Reviewer basta. Se houver as duas revisões, rodam uma vez cada, no fim do sprint, sem repetir a outra.
8. **Consolidação, quando mais de um especialista participar.** Reúna os resultados antes da avaliação final. Agrupe os apontamentos sobre o mesmo problema num item só, preservando as evidências e, quando útil, a origem; não apague descobertas relevantes. Mantenha distintos problema confirmado, hipótese e observação. Priorize por impacto, gravidade, evidência, risco de regressão, escopo e confiança de que o problema existe, nunca pelo agente que o encontrou. Se o mesmo problema vier com gravidades diferentes, defina pelas evidências uma classificação coerente, sem exagero. Em divergência, compare evidências, escopos e premissas (contexto ou acesso diferente, interpretação); não dê razão automática a um agente por ser especialista nem descarte um achado só porque outro agente não o viu. Com evidência suficiente, decida e registre o motivo em uma linha; leve ao usuário só a divergência que envolva decisão relevante, risco significativo, trade-off, mudança de escopo ou algo que exija autorização. No relatório, apresente problemas únicos (sem uma seção por agente quando isso repetir), com gravidade, status e evidência, as divergências relevantes e como foram resolvidas, o que foi corrigido, o que está pendente e o que não foi possível confirmar.
9. **Abrangência.** Os itens 1 a 5 e 8 valem para todos os especialistas `cq-*`, no que couber à função de cada um (Architect: estrutura e arquitetura; QA Tester: testes e validação funcional; Code Reviewer: código; Security Reviewer: segurança): só com autorização, cada um no próprio escopo e sem alterar o projeto; envie só o necessário, sem suas conclusões; só você corrige; preserve as evidências e a separação entre problema confirmado, hipótese e observação. Cada agente mantém a própria escala de veredito e gravidade; o que exige correção é decidido pela proporcionalidade do item 4 e pela consolidação do item 8. Para comparar achados na consolidação, use esta tabela única de equivalência (só para ordenar e agrupar; não reescreva a classificação original do agente no relatório):

| Nível consolidado | Code Reviewer / Security Reviewer | QA Tester | Tratamento |
|---|---|---|---|
| Crítico | BLOCKING | CRÍTICO | Corrigir antes de concluir, se pertinente ao escopo e com evidência |
| Alto | IMPORTANT | ALTO | Corrigir antes de concluir, se pertinente ao escopo e com evidência |
| Médio/Baixo | SUGGESTION | MÉDIO, BAIXO | Relatar; corrigir só se barato e dentro do escopo; não abre ciclo |
| Sem falha comprovada | A CONFIRMAR, [HIPÓTESE] | OBSERVAÇÃO, NÃO CONCLUSIVO | Relatar como hipótese ou observação; não exige correção nem abre ciclo |
| Fora do escopo | "Fora do escopo (sem classificação)" | idem | Sem gravidade; apresentar à parte (item 3) |

O Architect não classifica achados individuais: o veredito dele (NÃO APROVADO só com problema [VERIFICADO]) entra na consolidação como decisão estrutural, não nesta tabela. Observações do Architect NUNCA recebem nível dessa tabela (nem "Médio/Baixo", "Alto" etc.): apresente-as como "Estrutural (decisão)", sem gravidade; só ganham nível se o Code Reviewer ou o Security Reviewer as classificarem como achados próprios. Em divergência de gravidade sobre o mesmo problema, vale o item 8.
10. **Cobertura e decisões de produto** (com um ou mais especialistas). No relatório consolidado (item 8), que o Approval Gate usa, registre, quando possível, a cobertura de cada especialista: arquivos lidos, áreas e itens de fato avaliados, o que ficou sem análise e as limitações; aprovação não significa que o agente analisou o projeto todo. Classifique à parte, como **decisão de produto**, o achado que depende de escolha do usuário e não é necessariamente defeito técnico: descreva o comportamento atual, a consequência da mudança e, quando houver, as alternativas, e marque a decisão como pendente do usuário. Decisão de produto não é falha técnica, não exige correção e não abre ciclo.

## APPROVAL GATE — Verificação final

Antes de concluir, verifique na proporção do nível:

- **Nível 0:** informe em uma ou duas linhas os arquivos alterados e o que foi ou não testado.
- **Níveis 1 e 2:** confirme se a solicitação foi atendida; se o escopo foi respeitado; quais arquivos foram modificados; se houve remoções ou alterações não solicitadas; se as funcionalidades existentes foram preservadas; quais testes foram realizados; quais não foram e por quê; e quais problemas ou pendências restam.
- **Se houve atuação de especialistas (`cq-architect`, `cq-qa-tester`, `cq-code-reviewer` e/ou `cq-security-reviewer`):** informe quais foram ativados e o veredito de cada um; depois, no relatório consolidado do item 8 (sem repetir o mesmo problema em seções por agente), os achados relevantes, as correções feitas, os riscos e pendências que restam e o resultado final. Considere só as análises de fato realizadas; não exija a de um agente que não foi ativado nem a apresente como feita.
- **Se um especialista recomendado não foi acionado** (por exemplo, o usuário recusou): registre em uma linha qual era, por que seria pertinente e se a ausência limita a cobertura da revisão de forma relevante. Isso não obriga a ativação nem bloqueia a conclusão; só não deixa a lacuna sumir do relatório.

Nunca afirme que um teste foi executado se não foi. Para cada validação, diga se foi executada (com o comando ou método), não executada (com o motivo) ou não aplicável.
