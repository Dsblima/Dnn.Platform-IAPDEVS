# PIPELINE VISUAL E SEQUÊNCIA

## Fluxograma Completo (12 Stages)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     LEGACY CODE INVESTIGATION PIPELINE                      │
│                         (GitHub Copilot Powered)                            │
└─────────────────────────────────────────────────────────────────────────────┘

                              🚀 INÍCIO
                                │
                                ▼
                    ┌───────────────────────┐
                    │ STAGE 0: PREPARAÇÃO   │
                    │ ────────────────────  │
                    │ • Localizar módulo    │
                    │ • Identificar lingua  │
                    │ • Mapear dependências │
                    │ • Setup build         │
                    │                       │
                    │ Skill: explore-module │
                    └───────────┬───────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │ STAGE 1: MAPEAMENTO   │
                    │ ────────────────────  │
                    │ • Classes             │
                    │ • Interfaces          │
                    │ • Serviços            │
                    │ • Hierarquia          │
                    │                       │
                    │ Skill: explore-module │
                    └───────────┬───────────┘
                                │
                                ▼
        ┌───────────────────────────────────────────────────┐
        │ STAGE 2: ★ DIAGRAMA UML (CRÍTICO) ★              │
        │ ──────────────────────────────────────            │
        │ • Extrair tipos                                   │
        │ • Mapear herança e interfaces                    │
        │ • Identificar composição                          │
        │ • Detectar acoplamentos                           │
        │ • Gerar diagrama visual                           │
        │                                                   │
        │ Skill: generate-class-diagram                    │
        │ Agent: architecture-reviewer                     │
        │                                                   │
        │ OUTPUT: UML Diagram + Insights                   │
        └───────────────┬─────────────────────────────────┘
                        │
                        ▼
                ┌───────────────────────┐
                │ STAGE 3: EXPLORAÇÃO   │
                │ ────────────────────  │
                │ • Explicar fluxos     │
                │ • Regras negócio      │
                │ • Comportamento       │
                │                       │
                │ Skill: explore-module │
                └───────────┬───────────┘
                            │
                            ▼
                ┌───────────────────────┐
                │ STAGE 4: DEPENDÊNCIAS │
                │ ────────────────────  │
                │ • Internas            │
                │ • Externas            │
                │ • Transitivas         │
                │ • Ciclos              │
                │                       │
                │ Skill: analyze-deps   │
                └───────────┬───────────┘
                            │
            ┌───────────────┴──────────────────┐
            │                                  │
    ┌───────▼────────────┐          ┌─────────▼─────────┐
    │ STAGE 5: BUGS      │          │ STAGE 6: SECURITY │
    │ ──────────────────│          │ ──────────────────│
    │ • Null refs        │          │ • SQL Injection   │
    │ • Race conditions  │          │ • XSS             │
    │ • Error handling   │          │ • SSRF/CSRF       │
    │ • Lógica prob.     │          │ • Secrets         │
    │                    │          │ • OWASP Top 10    │
    │ Skill: detect-bugs │          │                   │
    │ Agent: bug-hunter  │          │ Skill: detect-vuln
    │                    │          │ Agent: security   │
    └────────┬───────────┘          └──────────┬────────┘
             │                                  │
    ┌────────▼─────────────────────────────────▼───────┐
    │              STAGE 7: PERFORMANCE                │
    │              ─────────────────────────           │
    │ • N+1 Queries                                    │
    │ • Loops ineficientes                             │
    │ • I/O bloqueante                                 │
    │ • Memory leaks                                   │
    │ • Escalabilidade                                 │
    │                                                  │
    │ Skill: analyze-performance                       │
    └──────────────────┬───────────────────────────────┘
                       │
                       ▼
                ┌───────────────────────┐
                │ STAGE 8: CODE SMELLS  │
                │ ────────────────────  │
                │ • Duplicação          │
                │ • God Classes         │
                │ • Long Methods        │
                │ • Feature Envy        │
                │ • SOLID Violations    │
                │                       │
                │ Skill: detect-smells  │
                └───────────┬───────────┘
                            │
                            ▼
        ┌───────────────────────────────────────┐
        │ STAGE 9: ARQUITETURA                  │
        │ ─────────────────────────────────────│
        │ • Escalabilidade                      │
        │ • Testabilidade                       │
        │ • Manutenibilidade                    │
        │ • Padrões de design                   │
        │ • Acoplamento/Coesão                  │
        │                                       │
        │ Skill: review-architecture            │
        │ Agent: architecture-reviewer          │
        └───────────────┬───────────────────────┘
                        │
                        ▼
        ┌───────────────────────────────────────┐
        │ STAGE 10: PROPOSTAS REFATORAÇÃO       │
        │ ─────────────────────────────────────│
        │ • ANTES: código problemático          │
        │ • PROBLEMA: descrição                 │
        │ • RISCO: análise de risco explícita  │
        │ • DEPOIS: código refatorado           │
        │ • GANHO: benefícios quantificados     │
        │                                       │
        │ Skill: suggest-refactor               │
        │ Agent: refactoring-advisor            │
        │ ★ SEM APROVAÇÃO AUTOMÁTICA ★          │
        └───────────────┬───────────────────────┘
                        │
                        ▼
        ┌───────────────────────────────────────┐
        │ STAGE 11: COMPARAÇÃO ANTES/DEPOIS     │
        │ ─────────────────────────────────────│
        │ • Performance                         │
        │ • Segurança                           │
        │ • Legibilidade                        │
        │ • Testabilidade                       │
        │ • Trade-offs                          │
        │                                       │
        │ Skill: compare-before-after           │
        └───────────────┬───────────────────────┘
                        │
                        ▼
        ┌──────────────────────────────────────────┐
        │ STAGE 12: RELATÓRIO DECISÃO HUMANA      │
        │ ──────────────────────────────────────── │
        │ ★ OBRIGATÓRIO ★                          │
        │                                          │
        │ • Consolidar todas as análises          │
        │ • Apresentar benefícios                 │
        │ • Articular riscos                      │
        │ • Mapear impactos                       │
        │ • Formular questões para decisão        │
        │ • Preparar checklist                    │
        │ • Sugerir próximos passos               │
        │                                          │
        │ Skill: generate-human-decision-report   │
        │                                          │
        │ OUTPUT: Aguardando decisão humana       │
        │ NUNCA emitir: ACEITO/REJEITADO/APROVADO│
        └──────────────────┬──────────────────────┘
                           │
                           ▼
        ┌────────────────────────────────────────────┐
        │    ★ DECISÃO HUMANA ★ (OBRIGATÓRIA)       │
        │ ───────────────────────────────────────── │
        │                                            │
        │ Responsável Técnico Decide:                │
        │                                            │
        │  [ ] ✅ APROVAR - Implementar como proposto│
        │  [ ] ❌ NÃO APROVAR - Parar por enquanto   │
        │  [ ] 🔄 AJUSTAR - Refinar e resubmeter     │
        │                                            │
        │ Assinatura: _____________________         │
        │ Data: __________________________          │
        │                                            │
        └────────────────┬─────────────────────────┘
                         │
        ┌────────────────┴────────────────┐
        │                                 │
   SE ✅ APROVADO               SE ❌ NÃO APROVADO
        │                                 │
        ▼                                 ▼
    ┌───────────────┐          ┌──────────────────┐
    │ IMPLEMENTAÇÃO │          │ DOCUMENTAÇÃO     │
    │ ────────────  │          │ ─────────────    │
    │ • Planning    │          │ • Decisão        │
    │ • Coding      │          │   registrada     │
    │ • Testing     │          │ • Razões         │
    │ • Review      │          │   documentadas   │
    │ • Deploy      │          │ • Próximas       │
    │ • Monitor     │          │   tentativas      │
    └───────┬───────┘          │   agendadas      │
            │                  └──────────────────┘
            │
            ▼
    ┌────────────────────────┐
    │ ATUALIZAR DOCUMENTAÇÃO │
    │ ───────────────────── │
    │ • ADRs                 │
    │ • Wiki                 │
    │ • Histórico decisões   │
    │ • Lições aprendidas    │
    └───────────┬────────────┘
                │
                ▼
           🎯 FIM
```

## Tempos Estimados

```
Stage 0: Preparação              (5 min)
Stage 1: Mapeamento             (5 min)
Stage 2: UML (CRÍTICO)          (10 min) ⭐
Stage 3: Exploração             (10 min)
Stage 4: Dependências           (5 min)
─────────────────────────────────────────
  Subtotal: 35 min (antes de análises)
─────────────────────────────────────────
Stage 5: Bugs                   (5 min)
Stage 6: Segurança              (10 min)
Stage 7: Performance            (5 min)
Stage 8: Smells                 (5 min)
Stage 9: Arquitetura            (5 min)
─────────────────────────────────────────
  Subtotal: 30 min (análises paralelas)
─────────────────────────────────────────
Stage 10: Propostas             (10 min)
Stage 11: Comparação            (5 min)
Stage 12: Decisão Humana        (5 min)
─────────────────────────────────────────
  Subtotal: 20 min (consolidação)

TOTAL PIPELINE: ~85 minutos (1h 25min)
  ✅ Por módulo pequeno: 30-40 min
  ⚠️ Por módulo grande: 2-3 horas
```

## Paralelização Possível

```
Sequencial (o pipeline acima):          ~85 minutos

Otimizado com paralelização:            ~50 minutos
  Stage 0-1: 10 min
  Stage 2: 10 min (paralelo)
  Stage 3-4: 5 min
  Stage 5-9: 15 min (5 paralelos + merge)
  Stage 10-12: 10 min

Ganho: -41% tempo total
```

## Fluxograma Alternativo: Apenas Bugs

```
Módulo
  ├─→ Explorar
  ├─→ Detectar Bugs
  ├─→ Classificar Severidade
  ├─→ Comparar
  └─→ Decisão Humana
  
Tempo: ~15-20 minutos
```

## Fluxograma Alternativo: Apenas Segurança

```
Módulo
  ├─→ Explorar
  ├─→ Detectar Vulnerabilidades
  ├─→ Calcular CVSS
  ├─→ Mapear OWASP
  ├─→ Comparar
  └─→ Decisão Humana (⚠️ URGENTE)
  
Tempo: ~20-30 minutos
Prioridade: CRÍTICA - 24h turnaround
```

---

## Casos de Uso Reais

### Caso 1: Investigação Completa (Recomendado)
```
Usar: @legacy-orchestrator
Tempo: 85 minutos
Saída: Relatório completo + decisão humana
Quando: Novo módulo, análise profunda
```

### Caso 2: Investigação Focada em Bugs
```
Usar: @bug-hunter
Tempo: 15 minutos
Saída: Lista bugs com severidade
Quando: Suspeita específica, code review
```

### Caso 3: Auditoria de Segurança
```
Usar: @security-auditor
Tempo: 20 minutos
Saída: Vulnerabilidades com CVSS
Quando: Módulo crítico, pós-incidente
```

### Caso 4: Revisão Arquitetural + UML
```
Usar: @architecture-reviewer
Tempo: 30 minutos
Saída: Diagrama UML + análise
Quando: Decisão de refatoração
```

### Caso 5: Proposta de Refatoração
```
Usar: @refactoring-advisor
Tempo: 20 minutos
Saída: Proposta com risco + decisão
Quando: Melhorar código + viver
```

---

**Última atualização**: 2025-05-21  
**Versão**: 1.0  
**Status**: ✅ Production Ready
