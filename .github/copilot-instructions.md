# GitHub Copilot Legacy Code Investigation System

## Overview

Este sistema coordena a investigação completa de código legado usando um conjunto especializado de Agents e Skills. Cada componente tem responsabilidades bem definidas e segue um pipeline obrigatório com aprovação humana.

## Princípios Fundamentais

### ✔ O que a IA FAZ:
- Analisa e mapeia código
- Identifica problemas potenciais
- Gera diagramas e relatórios
- Sugere melhorias
- Compara versões
- Fornece evidências para decisão

### ✘ O que a IA NÃO FAZ:
- **Aprova mudanças** - Decisão final = humana
- **Assume aceite técnico** - Requer aprovação explícita
- **Decide implantação** - Responsável técnico que decide
- **Considera refatoração concluída** - Sem aprovação = não conta

## Arquitetura do Sistema

```
AGENTS (Orquestradores)
    ├── legacy-orchestrator      → Coordena pipeline completo
    ├── bug-hunter               → Invoca detect-bugs + verify
    ├── security-auditor         → Invoca detect-vulnerabilities
    ├── architecture-reviewer    → Invoca generate-class-diagram + review-architecture
    └── refactoring-advisor      → Invoca suggest-refactor + compare

SKILLS (Capacidades Atômicas)
    ├── explore-module                    → Mapear estrutura
    ├── generate-class-diagram            → Gerar UML (CRÍTICA)
    ├── analyze-dependencies              → Mapear dependências
    ├── detect-bugs                       → Encontrar bugs
    ├── detect-vulnerabilities            → Auditar segurança
    ├── analyze-performance               → Identificar gargalos
    ├── detect-code-smells                → Olfato de código
    ├── review-architecture               → Avaliar arquitetura
    ├── suggest-refactor                  → Propor refatorações
    ├── compare-before-after              → Comparar versões
    ├── generate-report                   → Relatório técnico
    └── generate-human-decision-report    → Decisão humana
```

## Pipeline Obrigatório

```
┌─────────────────────────────────────────────────────────────┐
│ STAGE 0: PREPARAÇÃO                                         │
├─────────────────────────────────────────────────────────────┤
│ Identificar: linguagem, framework, dependências, build      │
│ Skill: explore-module                                       │
└───────────────┬─────────────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────────────┐
│ STAGE 1: MAPEAMENTO ESTRUTURAL                              │
├─────────────────────────────────────────────────────────────┤
│ Mapear módulos, classes, interfaces, serviços               │
│ Skill: explore-module                                       │
└───────────────┬─────────────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────────────┐
│ STAGE 2: GERAÇÃO DIAGRAMA UML ★ CRÍTICO ★                  │
├─────────────────────────────────────────────────────────────┤
│ Gerar representação visual antes de análise profunda        │
│ Mostrar: classes, interfaces, herança, composição,         │
│ dependências, acoplamentos, relacionamentos                 │
│ Identificar: classes centrais, altamente acopladas,        │
│ candidatas a refatoração                                    │
│ Skill: generate-class-diagram                              │
│ Agent: architecture-reviewer                               │
└───────────────┬─────────────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────────────┐
│ STAGE 3: EXPLORAÇÃO DO LEGADO                               │
├─────────────────────────────────────────────────────────────┤
│ Explicar fluxos, funções, regras de negócio                 │
│ Skill: explore-module                                       │
└───────────────┬─────────────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────────────┐
│ STAGE 4: ANÁLISE DEPENDÊNCIAS                               │
├─────────────────────────────────────────────────────────────┤
│ Mapear: internas, externas, transitivas                     │
│ Skill: analyze-dependencies                                │
└───────────────┬─────────────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────────────┐
│ STAGE 5: BUSCA DE BUGS ★ PARALELO ★                        │
├──────────────────────────────────────────────────────────────┤
│ Detectar: null refs, race conditions, error handling        │
│ Skill: detect-bugs                                         │
│ Agent: bug-hunter                                          │
└───────────────┬─────────────────────────────────────────────┘
                │
         ┌──────┴──────┐
         │             │
    ┌────▼──┐    ┌─────▼──────┐
    │STAGE 6│    │STAGE 7     │
    │SEGUR. │    │PERFORMANCE│
    └────┬──┘    └─────┬──────┘
         │             │
┌────────▼─────────────▼─────────────────────────────────────┐
│ STAGE 6: AUDITORIA SEGURANÇA                               │
├─────────────────────────────────────────────────────────────┤
│ Detectar: SQL Injection, XSS, SSRF, CSRF, secrets,         │
│ OWASP, unsafe deserialization                              │
│ Skill: detect-vulnerabilities                             │
│ Agent: security-auditor                                   │
└───────────────┬─────────────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────────────┐
│ STAGE 7: ANÁLISE PERFORMANCE                                │
├─────────────────────────────────────────────────────────────┤
│ Detectar: N+1, loops ruins, I/O, vazamento memória         │
│ Skill: analyze-performance                                │
└───────────────┬─────────────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────────────┐
│ STAGE 8: CODE SMELLS                                        │
├─────────────────────────────────────────────────────────────┤
│ Detectar: duplicação, SOLID, complexidade, acoplamento      │
│ Skill: detect-code-smells                                 │
└───────────────┬─────────────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────────────┐
│ STAGE 9: REVISÃO ARQUITETURA                                │
├─────────────────────────────────────────────────────────────┤
│ Avaliar: escalabilidade, testabilidade, manutenibilidade    │
│ Skill: review-architecture                                │
│ Agent: architecture-reviewer                              │
└───────────────┬─────────────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────────────┐
│ STAGE 10: PROPOSTAS REFATORAÇÃO                             │
├─────────────────────────────────────────────────────────────┤
│ Gerar: ANTES, PROBLEMA, RISCO, DECISÃO, DEPOIS, GANHO       │
│ Skill: suggest-refactor                                   │
│ Agent: refactoring-advisor                                │
│ ★ SEM APROVAÇÃO AUTOMÁTICA ★                               │
└───────────────┬─────────────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────────────┐
│ STAGE 11: COMPARAÇÃO ANTES/DEPOIS                           │
├─────────────────────────────────────────────────────────────┤
│ Avaliar: performance, segurança, legibilidade, acoplamento  │
│ Skill: compare-before-after                               │
└───────────────┬─────────────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────────────┐
│ STAGE 12: RELATÓRIO DECISÃO HUMANA ★ OBRIGATÓRIO ★         │
├─────────────────────────────────────────────────────────────┤
│ Emitir: benefícios, riscos, impactos, pendências, evidências│
│ Perguntas, checklist, próximos passos                       │
│ Skill: generate-human-decision-report                     │
│ NUNCA emitir: ACEITO, REJEITADO, APROVADO                  │
└───────────────┬─────────────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────────────┐
│ ★ DECISÃO HUMANA ★                                          │
├─────────────────────────────────────────────────────────────┤
│ Responsável técnico decide:                                 │
│ • Aprovar mudanças?                                         │
│ • Ajustar propostas?                                        │
│ • Rejeitar?                                                 │
│ • Solicitar análise adicional?                             │
└───────────────┬─────────────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────────────┐
│ ATUALIZAR DOCUMENTAÇÃO                                      │
├─────────────────────────────────────────────────────────────┤
│ Consolidar decisões em documentação viva                    │
│ Manter histórico de decisões                                │
└─────────────────────────────────────────────────────────────┘
```

## Como Usar

### Iniciar Investigação Completa
```
@legacy-orchestrator
Analisar módulo [nome] do DNN Platform
```

### Investigar Bugs Específicos
```
@bug-hunter
Investigar classe [Nome]
```

### Auditoria de Segurança
```
@security-auditor
Auditar módulo [nome]
```

### Gerar Diagrama UML
```
@architecture-reviewer
Gerar diagrama UML do módulo [nome]
```

### Propor Refatoração
```
@refactoring-advisor
Analisar refatoração para [componente]
```

## Processo de Aprovação Humana

### NUNCA Aceito Automático
- Toda sugestão de refatoração requer análise humana
- Toda mudança requer aprovação explícita
- Decisão final = sempre responsável técnico

### Checklist Obrigatório
```
[ ] Entendi o problema (IA explicou bem?)
[ ] Concordo com a análise (evidências convincentes?)
[ ] Risco é aceitável (posso mitigar?)
[ ] Benefício justifica esforço (vale a pena?)
[ ] Impacto em outros módulos? (verificado?)
[ ] Testes cobrem mudança? (suficiente?)
[ ] Documentação será atualizada? (sim?)
[ ] Posso reverter se necessário? (sim?)
[ ] Equipe foi comunicada? (sim?)
[ ] Próximos passos claros? (sim?)
```

## Estrutura de Relatórios

Todos os relatórios seguem este template:

```markdown
# INVESTIGAÇÃO: [Módulo/Componente]

## RESUMO EXECUTIVO
- Propósito da investigação
- Achados principais (3-5 itens)
- Recomendação (sem aprovar)

## MAPA ESTRUTURAL
[Diagrama UML gerado]

## ACHADOS DETALHADOS

### 1. [Categoria: Bugs/Segurança/Performance/etc]
- **Severidade**: Alta/Média/Baixa
- **Localização**: [Arquivo:Linha]
- **Problema**: [Descrição]
- **Evidência**: [Código]
- **Impacto**: [O que vai acontecer]
- **Risco**: [Se não corrigir]

## PROPOSTAS REFATORAÇÃO
Cada proposta segue:
```
### Proposta N: [Título]
- **ANTES**: [Código atual]
- **PROBLEMA**: [O que está errado]
- **RISCO**: [Risco da mudança]
- **DECISÃO**: [Responsável técnico decide]
- **DEPOIS**: [Código sugerido]
- **GANHO**: [Benefício esperado]
```

## QUESTÕES PARA DECISÃO HUMANA
1. [Pergunta específica]
2. [Pergunta específica]
3. [Pergunta específica]

## PRÓXIMOS PASSOS
- [ ] Ação humana 1
- [ ] Ação humana 2
- [ ] Ação humana 3

## HISTÓRICO DE DECISÕES
[Rastreabilidade de aprovações]
```

## Agents Disponíveis

Ver `.github/agents/` para detalhes completos de cada agent.

### legacy-orchestrator
- **Quando**: Análise completa desde o início
- **Responsabilidade**: Coordenar todo pipeline
- **Saída**: Pipeline completo executado

### bug-hunter
- **Quando**: Investigar bugs específicos
- **Responsabilidade**: Explorar código
- **Saída**: Bugs identificados com severidade

### security-auditor
- **Quando**: Auditoria de segurança obrigatória
- **Responsabilidade**: Analisar vulnerabilidades
- **Saída**: Vulnerabilidades com CVSS

### architecture-reviewer
- **Quando**: Avaliar arquitetura e gerar UML
- **Responsabilidade**: Revisão arquitetural completa
- **Saída**: Diagrama UML + análise

### refactoring-advisor
- **Quando**: Propostas de refatoração
- **Responsabilidade**: Sugerir melhorias
- **Saída**: Propostas COM RISCOS (não aprovadas)

## Skills Disponíveis

Ver `.github/skills/` para detalhes completos de cada skill.

| Skill | Propósito | Entrada | Saída |
|-------|----------|---------|-------|
| explore-module | Mapear estrutura | Caminho | Mapa estrutural |
| generate-class-diagram | Gerar UML ★ | Módulo | Diagrama ASCII/Mermaid |
| analyze-dependencies | Mapear deps | Componente | Grafo de deps |
| detect-bugs | Encontrar bugs | Código | Lista bugs |
| detect-vulnerabilities | Auditar segurança | Código | Vulnerabilidades |
| analyze-performance | Gargalos | Código | Gargalos identificados |
| detect-code-smells | Olfato | Código | Code smells |
| review-architecture | Arquitetura | Módulo | Avaliação arquitetural |
| suggest-refactor | Refatoração | Código | Propostas (não aprovadas) |
| compare-before-after | Comparação | Antes/Depois | Análise comparativa |
| generate-report | Relatório | Dados | Relatório técnico |
| generate-human-decision-report | Decisão humana | Análises | Relatório decisão |

## Estratégia Multi-Linguagem

Este sistema foi projetado para suportar múltiplas linguagens:

- **C# / .NET** (DNN Platform - foco atual)
- **Java**
- **Python**
- **JavaScript/TypeScript**
- **Go**
- **Rust**

Cada skill adapta-se automaticamente à linguagem detectada.

## Convenções

1. **Sempre context**: Incluir stack trace, arquivo, linha
2. **Sempre evidência**: Mostrar código, não apenas texto
3. **Sempre risco**: Explicar o que pode dar errado
4. **Sempre humano**: Nunca aprovar automaticamente
5. **Sempre rastreabilidade**: Registrar decisões

## Contato & Escalação

- **Dúvida técnica**: Consultar legacy-orchestrator
- **Risco de segurança**: Escalar para security-auditor
- **Decisão arquitetural**: Escalular para architecture-reviewer
- **Decisão final**: Sempre responsável técnico/líder

---

**Última atualização**: 2025
**Versão**: 1.0 - Production Ready
**Status**: ✅ Operacional

<!-- SPECKIT START -->
For additional context about technologies to be used, project structure,
shell commands, and other important information, read the current plan
<!-- SPECKIT END -->
