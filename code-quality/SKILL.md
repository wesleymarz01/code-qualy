---
name: code-quality
description: Padrão de qualidade de código do usuário. Use ao implementar, corrigir, revisar ou refatorar código em qualquer projeto — prioriza simplicidade, preservação do código que já funciona, menor alteração necessária e registro de revisões para evitar retrabalho e consumo excessivo de contexto.
---

# Skill: Code Quality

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
7. Registre revisões e correções relevantes para evitar retrabalho futuro.

## Princípio fundamental

Não altere código saudável sem necessidade.

A prioridade é produzir código funcional, seguro, eficiente, simples de manter e consistente com a arquitetura existente, evitando refatorações desnecessárias, revisões repetitivas e consumo excessivo de contexto.

Qualidade significa melhorar quando necessário e saber preservar quando já está correto.
