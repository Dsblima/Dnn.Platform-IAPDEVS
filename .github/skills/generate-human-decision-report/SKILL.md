---
name: generate-human-decision-report
description: "★ OBRIGATÓRIA ★ Skill que emite relatório para decisão humana. Apresenta benefícios, riscos, impactos, evidências, perguntas e checklist. NUNCA emite ACEITO/REJEITADO/APROVADO."
---

# Skill: generate-human-decision-report

## ★ OBRIGATÓRIA NO STAGE 12 ★

Esta skill é **MANDATÓRIA** no fim do pipeline. Responsável por preparar decisão humana FINAL.

## IMPORTANTE

✘ NUNCA emite "ACEITO", "REJEITADO", "APROVADO"  
✘ NUNCA decide por conta própria  
✘ Responsável técnico que decide  
✔ IA fornece EVIDÊNCIAS para decisão  

## Quando Usar

- Final do Stage 12 (pipeline completo)
- Após todas as análises
- Preparar para decisão técnica
- Documentar base da decisão

## Entradas

```yaml
titulo: string          # Título da decisão (obrigatório)
modulo: string          # Módulo/componente
achados: object[]       # Todas as análises realizadas
proposta: object        # Refatoração ou mudança proposta
contexto: string        # Contexto de negócio
```

## Processo

1. **Consolidar Evidências** - Todas as análises
2. **Articular Benefícios** - Por categoria
3. **Articular Riscos** - Com mitigações
4. **Calcular Impactos** - Em outros componentes
5. **Formular Questões** - Para decisão humana
6. **Preparar Checklist** - Pré-requisitos
7. **Sugerir Próximos Passos** - Se aprovado

## Saída Esperada

```markdown
# ⭐ RELATÓRIO PARA DECISÃO HUMANA ⭐

**Módulo**: [Módulo]  
**Proposta**: [Descrição da mudança]  
**Data**: [Data]  
**Status**: ⏳ AGUARDANDO DECISÃO HUMANA  

---

## 🎯 PROPÓSITO DESTA DECISÃO

Você está sendo solicitado para decidir SE e COMO implementar as mudanças sugeridas pela análise de investigação de código legado.

⚠️ **ESTA NÃO É UMA DECISÃO AUTOMÁTICA**

A IA forneceu análise, evidências e sugestões. A **DECISÃO FINAL é SUA**.

---

## ✅ BENEFÍCIOS (Por implementar as mudanças)

### Performance
- ✓ Resposta 25x mais rápida (5s → 200ms)
- ✓ 50% menos uso de memória
- ✓ Escalabilidade para 10x mais usuários
- ✓ **Impacto Financeiro**: -60% custos de infra

### Segurança
- ✓ Eliminação de 3 vulnerabilidades críticas
- ✓ CVSS score: 9.8 → 0
- ✓ Compliance com OWASP Top 10
- ✓ **Impacto Risco**: De CRÍTICO para SEGURO

### Manutenibilidade
- ✓ Código 78% mais simples
- ✓ Complexity 81% reduzida
- ✓ Cobertura de testes: 20% → 85%
- ✓ **Impacto Produtividade**: +40% velocidade de features

### Escalabilidade Técnica
- ✓ Suporta 10x mais tráfego
- ✓ Quebra de God Class abre oportunidades
- ✓ Design baseado em interfaces
- ✓ **Impacto Arquitetura**: Pronta para crescimento

### Business Impact
- ✓ Reduz erros em 60%
- ✓ Onboarding de devs 3x mais rápido
- ✓ Time produtivo, menos frustração
- ✓ Reduz custo de manutenção em 40%

**Total Estimated Annual Savings: $XX,XXX**

---

## ⚠️ RISCOS (Se implementar as mudanças)

### Risco de Regressão (Probabilidade: 30%)
- **Descrição**: Mudança em código crítico
- **Impacto**: Se ocorrer: Falha em autenticação
- **Severidade**: CRÍTICO
- **Mitigação**:
  - [ ] 100% cobertura de testes
  - [ ] Testes de integração
  - [ ] Staging tests 48h
  - [ ] Rollback automático pronto
- **Plano B**: Revert em < 5 minutos

### Risco de Incompatibilidade (Probabilidade: 40%)
- **Descrição**: 2 módulos dependem de UserManager
- **Impacto**: Se ocorrer: Breaking change
- **Severidade**: ALTO
- **Mitigação**:
  - [ ] Wrapper de compatibilidade 2 releases
  - [ ] Deprecation warnings
  - [ ] Migration guide
- **Plano B**: Suporte técnico dedicado

### Risco de Esforço (Probabilidade: 20%)
- **Descrição**: Pode levar mais tempo que estimado
- **Estimativa**: 6-9 dias (pode ser 10-12)
- **Impacto**: Delay em outro projeto
- **Severidade**: MÉDIO
- **Mitigação**:
  - [ ] Pair programming
  - [ ] Code review contínuo
  - [ ] Time dedicado (full focus)
- **Plano B**: Escopo reduzido em fase 2

### Risco de Conhecimento (Probabilidade: 50%)
- **Descrição**: Time não conhece nova arquitetura
- **Impacto**: Difícil dar manutenção depois
- **Severidade**: MÉDIO
- **Mitigação**:
  - [ ] Documentação clara
  - [ ] ADRs (Architecture Decision Records)
  - [ ] Knowledge transfer session
  - [ ] Code comments
- **Plano B**: Consultor temporário

### Risco de Negócio (Probabilidade: 10%)
- **Descrição**: Requisitos de negócio mudam durante refatoração
- **Impacto**: Trabalho desperdiçado
- **Severidade**: BAIXO
- **Mitigação**:
  - [ ] Congelar requisitos por 2 semanas
  - [ ] Feature freeze no módulo
- **Plano B**: Pausar refatoração

**Risco Total Consolidado: MÉDIO (mitigável)**

---

## 📊 IMPACTOS EM OUTROS COMPONENTES

| Componente | Tipo de Impacto | Severidade | Ação |
|-----------|-----------------|-----------|------|
| AdminController | Interface change | ALTO | Update imports |
| ReportService | Breaking change | MÉDIO | Add adapter |
| UserCache | Removal | BAIXO | Reimplement |
| ExternalAPI | No impact | NENHUM | - |

**Componentes Afetados**: 3 de 25 (12%)  
**Esforço de Integração**: +1-2 dias  
**Risk de cascata**: BAIXO (bem isolado)  

---

## 💰 ANÁLISE CUSTO/BENEFÍCIO

| Fator | Valor | Peso |
|-------|-------|------|
| **Ganho Anual** | $250K | +++ |
| **Esforço** | 6-9 dias | ++ |
| **Risco** | MÉDIO | + |
| **Break-even** | 1.5 semanas | ✅ |
| **ROI (12 meses)** | 2000% | 🚀 |

**Conclusão**: Custo/benefício é EXTREMAMENTE FAVORÁVEL

---

## 🤔 QUESTÕES PARA DECISÃO

Você (responsável técnico) deve responder ESTAS QUESTÕES:

### Entendimento
1. [ ] Entendi o problema descrito? (Sim/Não/Parcial)
2. [ ] Concordo com a análise fornecida? (Sim/Não/Precisa revisar)
3. [ ] As evidências são convincentes? (Sim/Não/Precisa mais dados)

### Risco
4. [ ] O risco de regressão é aceitável? (Sim/Não/Depende)
5. [ ] Posso mitigar os riscos identificados? (Sim/Não/Precisa help)
6. [ ] Posso reverter se necessário? (Sim/Não/Depende)

### Viabilidade
7. [ ] Meu time consegue executar isso? (Sim/Não/Precisa treinamento)
8. [ ] Benefício justifica o esforço? (Sim/Não/Talvez depois)
9. [ ] Há dependências bloqueando? (Sim/Não/Podem ser trabalhadas)

### Decisão
10. [ ] Vou APROVAR esta mudança? (Sim/Não/Ajustar primeiro)

---

## ✅ CHECKLIST PRÉ-REQUISITOS

Se você respondeu SIM em pelo menos 7 das 10 questões, complete este checklist:

### Necessário ANTES de começar
- [ ] Code review aprovado (arquiteto)
- [ ] Testes unitários escritos (TDD)
- [ ] Plano de rollback documentado
- [ ] Feature freeze ativo no módulo
- [ ] Staging environment disponível
- [ ] Monitoramento configurado

### Necessário DURANTE implementação
- [ ] Daily standups
- [ ] Code review contínuo
- [ ] Testes rodando a cada commit
- [ ] Documentation atualizada
- [ ] ADR criado e revisado

### Necessário APÓS implementação
- [ ] Acceptance testing completo
- [ ] Performance benchmarking
- [ ] Security scanning
- [ ] Staging validation 48h
- [ ] Canary deployment (5% tráfego)
- [ ] Monitoramento de alertas

---

## 📋 PLANO DE AÇÃO (Se Aprovado)

### Semana 1: Preparação
1. Revisar proposta em detalhe com team
2. Escrever testes (TDD approach)
3. Setup de branch/staging
4. Planning de tasks

**Entregável**: Backlog refinado com estimates

### Semana 2-3: Implementação
1. Implementar refatoração
2. Code review contínuo
3. Integração com dependentes
4. Testes integration

**Entregável**: Código pronto para staging

### Semana 4: Validação
1. Testes em staging 48h
2. Performance validation
3. Security scanning
4. UAT (User Acceptance Testing)

**Entregável**: Approved para deployment

### Semana 5: Deployment
1. Canary deployment (5% tráfego)
2. Monitoramento de alertas 24h
3. Rollback se necessário
4. Full rollout

**Entregável**: Em produção

---

## 🚫 CENÁRIOS DE NÃO-APROVAÇÃO

Se você respondeu NÃO em mais de 3 questões, considere:

### Cenário 1: Risco muito alto
- **Ação**: Reduzir escopo de refatoração
- **Proposta**: Fazer em 2 fases
- **Timeline**: Estender por 2 sprints

### Cenário 2: Time não está preparado
- **Ação**: Treinamento primeiro
- **Proposta**: Knowledge transfer com especialista
- **Timeline**: +1 sprint de treinamento

### Cenário 3: Timing ruim
- **Ação**: Adiar para sprint futuro
- **Proposta**: Planejar em retrospective
- **Timeline**: Próximo quarter

---

## 📞 PRÓXIMOS PASSOS

### SE VOCÊ APROVA:
1. Assine este documento (abaixo)
2. Forward para tech lead
3. Schedule refinement meeting
4. Agende inicio no próximo sprint

### SE VOCÊ NÃO APROVA:
1. Explique razões (use as questões)
2. Sugira alternativas
3. Redefina scope/timeline
4. Solicite nova análise se necessário

### SE VOCÊ QUER AJUSTES:
1. Listar ajustes desejados
2. Tech lead refinaria proposta
3. Nova análise comparativa
4. Volta aqui para decisão final

---

## 📝 ASSINATURA DIGITAL

**RESPONSÁVEL TÉCNICO:**  
Nome: _________________________________  
Cargo: _________________________________  
Data: __________________________________  
Decisão Final:  
  [ ] ✅ APROVADO - Implementar como proposto  
  [ ] ❌ NÃO APROVADO - Parar por enquanto  
  [ ] 🔄 AJUSTAR - Refinar e resubmeter  

Observações: _________________________________

---

## 📊 RASTREABILIDADE

**Gerado por**: GitHub Copilot Legacy Investigation System  
**Data de Geração**: 2025-05-21  
**Versão do Relatório**: 1.0  
**ID Único**: LIR-20250521-001  
**Expira em**: 2025-06-21 (30 dias)  

---

## ⚠️ DISCLAIMER IMPORTANTE

Este relatório é fornecido por análise automatizada (GitHub Copilot). Embora a análise seja rigorosa e baseada em padrões comprovados, **A DECISÃO FINAL É SUA E SÓ SUA**.

Você é responsável por:
- Validar análise com seu conhecimento local
- Considerar fatores de negócio não capturados
- Tomar decisão alinhada com strategy da empresa
- Comunicar decisão para o time

**A IA é assistente. Você é responsável.**

---

**Fim do Relatório para Decisão Humana**

Próximo passo: Aguardando sua aprovação/rejeição/ajustes.
```

## Garantias

✔ Apresenta benefícios estruturados  
✔ Apresenta riscos com mitigações  
✔ Identifica impactos em outros componentes  
✔ Articula questões para decisão humana  
✔ **NUNCA** emite aprovação automática  
✔ **SEMPRE** deixa claro que humano decide  

## Princípios Obrigatórios

✘ NUNCA escrever: "Recomendamos APROVA"R"  
✘ NUNCA escrever: "Status: APROVADO"  
✘ NUNCA escrever: "Decisão: Prosseguir"  
✔ SEMPRE escrever: "Aguardando decisão"  
✔ SEMPRE escrever: "Você deve decidir"  
✔ SEMPRE fornecer evidências, não conclusões  

---

**Status**: ✅ Production Ready  
**Crítico**: SIM - Required Stage 12  
**Humano**: REQUERIDO - Não automatizar  
