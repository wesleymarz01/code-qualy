# Code Qualy — skill e plugin de qualidade de código para o Claude Code

O **Code Qualy** é um projeto único: **1 skill principal** (`code-qualy`), distribuída por **1 plugin** (`code-qualy`) que a integra a **4 agentes especialistas**. Os agentes revisam e testam o trabalho **só quando vale a pena e só com a sua autorização**. O plugin não é um projeto à parte: é a forma de instalar a skill e os quatro agentes juntos.

## Que problema resolve

Assistentes de código costumam errar para dois lados: mudam código que já funcionava (refatoração por gosto, "melhorias" fora do pedido) ou entram em loops de revisão que consomem tempo e tokens sem ganho. O Code Qualy define um padrão único para o Claude:

- fazer a **menor alteração necessária** e preservar o que já funciona;
- **classificar o risco** da tarefa antes de começar e ajustar o rigor a ele;
- chamar **revisores independentes** só quando agregam valor, sem duplicar análises;
- **limitar os ciclos** de correção e revisão;
- **nunca afirmar** que algo foi testado quando não foi.

## Como funciona

### 1. Classificação da tarefa

| Nível | Quando | O que acontece |
|---|---|---|
| **0 — Simples** | alteração localizada, baixo risco | só as regras da skill; nenhum agente, nenhuma pergunta sobre especialistas |
| **1 — Moderado** | vários arquivos, lógica existente, impacto moderado | regras completas; o Claude **recomenda** um especialista em uma linha, sem ativá-lo |
| **2 — Alto risco** | autenticação, segurança, banco, migrações, exclusões, APIs públicas, refatoração estrutural | o Claude recomenda os especialistas, com o motivo, e **pede autorização** antes de ativá-los |

### 2. Os especialistas

| Agente | Papel | Quando entra | Ferramentas |
|---|---|---|---|
| `cq-architect` | estrutura, módulos, acoplamento, fluxo de dados, contratos, escolha de tecnologia | **antes** da implementação, em mudanças estruturais | Read, Grep, Glob |
| `cq-qa-tester` | testes funcionais, regressão, fluxos, casos de borda, critérios de aceitação | **depois** da implementação, quando há algo concreto a testar | Read, Grep, Glob, Bash |
| `cq-code-reviewer` | bugs, lógica, regressões, qualidade da implementação | revisão final | Read, Grep, Glob |
| `cq-security-reviewer` | autenticação, permissões/RLS, dados pessoais (LGPD), segredos, upload de arquivos, exposição de API | revisão final, **só** se a mudança tocar um desses temas | Read, Grep, Glob |

Todos usam o modelo Sonnet por padrão, nenhum edita arquivos e nenhum pode chamar outro agente. Cada um separa o que verificou do que é hipótese, e hipótese nunca vira bloqueio. O QA marca cada teste como `[EXECUTADO]`, `[ANALISADO]` ou `[NÃO EXECUTADO]`, não instala nem baixa pacotes sem autorização e confere por hash SHA-256 (e, com git, por `git status`) que o projeto ficou intacto.

### 3. Ordem de entrada

Só para os especialistas pertinentes e autorizados:

```
cq-architect (consulta antes de implementar)
        → implementação pelo Claude principal
        → cq-qa-tester (testa a implementação pronta)
        → cq-code-reviewer + cq-security-reviewer, se houver gatilho (revisão final)
```

### 4. Consolidação e ciclos

- **Consolidação:** quando mais de um especialista participa, o Claude junta os apontamentos sobre o mesmo problema num item só, preserva as evidências, prioriza por impacto e evidência (nunca pelo agente que achou) e só leva ao usuário divergências que envolvam decisão relevante, risco ou trade-off.
- **Limite global:** no máximo **2 ciclos** de correção e revisão por entrega, somando todos os especialistas. Os achados do QA entram no 1º ciclo junto com os da revisão final. No 2º ciclo, o mesmo especialista recebe só o diff das correções. Não há 3º ciclo automático: o que restar é apresentado com gravidade e riscos, e o Claude pede autorização para continuar.
- **Proporcionalidade:** observações e hipóteses vão para o relatório sem consumir ciclo.
- **Evidências e classificação:** cada achado mantém sua evidência, e o relatório separa problema confirmado, hipótese e observação. Quem pede a análise descreve o problema, os arquivos e as alterações, sem antecipar conclusões; um item sem alteração vai só com o pedido de verificar se o problema persiste.
- **Cobertura:** o relatório registra, quando possível, o que cada especialista de fato analisou (arquivos, áreas, itens) e o que ficou de fora. Aprovação de um agente não significa que ele revisou o projeto todo.
- **Decisões de produto:** um achado que depende de escolha sua, e não é necessariamente um defeito, aparece à parte, com o comportamento atual, a consequência e as alternativas. Fica pendente da sua decisão, sem virar correção obrigatória nem consumir ciclo.

### 5. Verificação final (Approval Gate)

Antes de concluir, o Claude informa o que foi alterado, o que foi testado (com o comando) e o que não foi (com o motivo), quais especialistas atuaram, o veredito de cada um e um relatório consolidado de achados, correções e pendências. Se um especialista recomendado não foi acionado (por exemplo, porque você recusou), o relatório diz qual era, por que seria pertinente e se a ausência limita a cobertura. Isso não bloqueia a conclusão nem obriga a ativação.

## Instalação

Requisito: Claude Code com suporte a plugins, skills e subagentes. Os agentes pedem acesso ao modelo Sonnet.

### Recomendado: plugin

Este repositório é ao mesmo tempo o plugin `code-qualy` e um marketplace com o mesmo nome. Dentro do Claude Code:

```
/plugin marketplace add wesleymarz01/code-qualy
/plugin install code-qualy@code-qualy
```

Nas versões do Claude Code em que o `/plugin install` aceita a opção `--marketplace` (testado na 2.1.318), dá para fazer em um passo. Se a sua versão não aceitar a opção, use os dois comandos acima.

```
/plugin install code-qualy --marketplace wesleymarz01/code-qualy
```

Pelo terminal, o equivalente é:

```bash
claude plugin marketplace add wesleymarz01/code-qualy
claude plugin install code-qualy@code-qualy
```

Abra uma sessão nova depois de instalar. Para conferir, rode `claude plugin details code-qualy`: ele deve listar 1 skill (`code-qualy`) e 4 agentes (`cq-*`).

- **Atualizar:** `claude plugin update code-qualy`
- **Desinstalar:** `claude plugin uninstall code-qualy`

> Não use o plugin e a instalação manual ao mesmo tempo: a skill e os agentes apareceriam duas vezes (`code-qualy` e `code-qualy:code-qualy`, `cq-architect` e `code-qualy:cq-architect`). Se você já fez a instalação manual, apague `~/.claude/skills/code-qualy` (ou `~/.claude/skills/code-quality`, nome usado antes da padronização) e `~/.claude/agents/cq-*.md` antes de instalar o plugin.

### Alternativa: instalação manual

Copie os arquivos para a pasta de configuração do Claude Code do seu usuário:

```bash
# macOS / Linux / Git Bash no Windows
git clone https://github.com/wesleymarz01/code-qualy.git
cd code-qualy
mkdir -p ~/.claude/skills ~/.claude/agents
cp -r skills/code-qualy ~/.claude/skills/
cp agents/cq-*.md ~/.claude/agents/
```

No Windows, `~/.claude` é `C:\Users\<usuario>\.claude`. Abra uma sessão nova depois de copiar. Para atualizar, repita a cópia. Para desinstalar, apague os mesmos arquivos.

## Como usar

- **Automático:** o Claude Code decide carregar a skill pela descrição quando a tarefa envolve implementar, corrigir, revisar ou refatorar código.
- **Manual:** digite `/code-qualy:code-qualy` (plugin) ou `/code-qualy` (instalação manual) para carregá-la explicitamente.
- **Especialistas:** o Claude recomenda e pede autorização. Você também pode pedir diretamente, por exemplo: "use o `cq-security-reviewer` nesta mudança". No plugin, os agentes aparecem com o prefixo `code-qualy:` (por exemplo, `code-qualy:cq-security-reviewer`).

### Exemplos

| Pedido | O que esperar |
|---|---|
| "Ajuste o espaçamento do botão de salvar" | Nível 0: a alteração e uma linha de resumo; nenhum agente |
| "Corrija o cálculo de desconto no carrinho" | Nível 1: correção, testes e, se você aceitar, `cq-qa-tester` e `cq-code-reviewer` |
| "Adicione exclusão de conta com remoção dos dados (LGPD)" | Nível 2: recomendação de `cq-qa-tester`, `cq-code-reviewer` e `cq-security-reviewer`, com autorização antes |
| "Divida o módulo de API em serviços por domínio" | Nível 2: `cq-architect` antes de implementar, depois QA e revisão final, se pertinentes |

## Limitações conhecidas

- **Ativação automática não garantida:** carregar a skill sozinha depende de o modelo escolher fazer isso pela descrição. Use o comando manual quando quiser ter certeza.
- **Regras por instrução:** as proibições do `cq-qa-tester` (não editar, não instalar, não testar em produção) estão nas instruções do agente. Ele tem acesso a Bash, que tecnicamente poderia escrever arquivos. Use as permissões do Claude Code se precisar de uma barreira rígida.
- **Retomar o mesmo agente no 2º ciclo** usa a ferramenta `SendMessage` do Claude Code. Se ela não estiver disponível no seu ambiente, abra o agente de novo enviando só o diff das correções.
- **Agentes de plugins:** se você usa plugins com revisores próprios, a skill orienta o Claude a preferir os `cq-*` dentro deste fluxo. Isso não desativa os plugins.
- **Idioma:** as instruções estão em português do Brasil.
- **Ambiente de validação:** a skill foi desenvolvida e testada no Claude Code em Windows, em projetos TypeScript/Vite e Supabase.

## Estrutura

```
.claude-plugin/
  plugin.json              manifesto do plugin code-qualy
  marketplace.json         marketplace com o mesmo nome, apontando para este repositório
skills/code-qualy/
  SKILL.md                 regras, níveis, fluxo dos especialistas, ciclos e verificação final
agents/
  cq-architect.md
  cq-code-reviewer.md
  cq-qa-tester.md
  cq-security-reviewer.md
```

## Nome e identificadores

- **Nome oficial:** Code Qualy (sempre com Y). Nomes anteriores, como Skill Coach Quali, Code Quali e `code-quality`, não são mais usados.
- **Skill e plugin:** `code-qualy`.
- **Agentes:** o prefixo `cq-` significa **C**ode **Q**ualy. Os nomes `cq-architect`, `cq-code-reviewer`, `cq-qa-tester` e `cq-security-reviewer` foram mantidos.
- **Repositório:** `wesleymarz01/code-qualy`. O nome anterior era `claude-skill-code-quality`, e o GitHub redireciona os endereços antigos.

## License

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

Code Qualy is licensed under the Apache License 2.0.

Copyright 2026 Wesley Martins.

See the [LICENSE](LICENSE) file for details.
