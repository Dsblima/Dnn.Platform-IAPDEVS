# PROCESSO DE APROVAÇÃO E DECISÃO HUMANA

## Princípio Fundamental

**IA fornece análise e evidência. Humanos tomam decisões.**

Esta não é uma sistema de auto-remediação. Toda mudança requer aprovação explícita do responsável técnico.

## O Que NÃO Fazer (Proibições Absolutas)

```
✘ NUNCA aceitar automaticamente sugestão de refatoração
✘ NUNCA implementar mudanças sem aprovação humana
✘ NUNCA ignorar avisos de risco
✘ NUNCA saltar validação em staging
✘ NUNCA fazer deploy em sexta-feira 17h
✘ NUNCA remover testes mesmo que passem
✘ NUNCA confiar 100% em análise automatizada
✘ NUNCA deixar de documentar decisão tomada
✘ NUNCA pressionar time por timeline
✘ NUNCA considerar refatoração "pronta" sem aprovação final
```

## O Que Fazer (Obrigações)

```
✓ Ler relatório completamente
✓ Entender as evidências apresentadas
✓ Fazer perguntas se algo não estiver claro
✓ Consultar arquiteto/tech lead se dúvidas
✓ Validar análise com seu conhecimento local
✓ Documentar sua decisão (aprovação/rejeição/ajustes)
✓ Comunicar decisão para o time
✓ Rastrear decisão para auditoria
✓ Rever se contexto mudar
✓ Atualizar documentação viva (wiki/ADRs)
```

## Questões para Fazer a Si Mesmo

### Antes de Aprovar
1. **Entendi o problema?**
   - Posso explicar para alguém em 1 minuto?
   - As evidências fazem sentido?

2. **Concordo com a análise?**
   - Já encontrei este problema?
   - Existem exceções que IA não viu?

3. **Risco é aceitável?**
   - Posso viver com 30% chance de regressão?
   - Tenho plano B para rollback?

4. **Benefício justifica esforço?**
   - 6-9 dias de trabalho vale a pena?
   - Há prioridades mais urgentes?

5. **Meu time consegue?**
   - Time tem tempo?
   - Time tem conhecimento?
   - Preciso de suporte externo?

6. **Contexto é adequado?**
   - Não estou em sprint crítico?
   - Não há dependências bloqueando?
   - Timing é bom?

### Se respondeu NÃO em 2+: **Não aprovare ainda**

## Processo de Aprovação

### Fase 1: Revisar (30 minutos)

1. **Ler Relatório Completo**
   - [ ] Entendi o escopo
   - [ ] Revei diagrama UML
   - [ ] Revisar achados críticos
   - [ ] Revisar riscos

2. **Validar Análise**
   - [ ] Concordo com bugs encontrados?
   - [ ] Vulnerabilidades parecem reais?
   - [ ] Performance issues são reais?
   - [ ] Propostas fazem sentido?

3. **Fazer Perguntas**
   - Perguntou: "Por que esse bug não foi achado antes?"
   - Perguntou: "Este risco pode ser mitigado?"
   - Perguntou: "Outros time já lidam com isso?"

### Fase 2: Consultar (15 minutos)

Se dúvidas, consulte:
- [ ] Arquiteto para decisões de design
- [ ] Tech lead para viabilidade
- [ ] Security para aprovação de vulnerabilidades
- [ ] Product para impacto em roadmap

### Fase 3: Decidir (5 minutos)

Preencha o formulário de decisão:

```
┌─────────────────────────────────────┐
│ FORMULÁRIO DE DECISÃO               │
├─────────────────────────────────────┤
│                                     │
│ Responsável: ___________________    │
│ Data: ___________________________    │
│ Módulo: __________________________   │
│                                     │
│ Questões Respondidas:               │
│ [ ] Entendi o problema?             │
│ [ ] Concordo com análise?           │
│ [ ] Risco é aceitável?              │
│ [ ] Benefício justifica?            │
│ [ ] Team consegue executar?         │
│ [ ] Timing é apropriado?            │
│                                     │
│ Decisão Final:                      │
│ [ ] ✅ APROVAR - Implementar        │
│ [ ] ❌ NÃO APROVAR - Parar          │
│ [ ] 🔄 AJUSTAR - Refinar e voltar   │
│                                     │
│ Justificativa (2-3 linhas):         │
│ ___________________________________ │
│ ___________________________________ │
│                                     │
│ Assinado Digitalmente:              │
│ ___________________________________ │
│                                     │
└─────────────────────────────────────┘
```

### Fase 4: Comunicar (10 minutos)

1. **Comunique para o Time**
   ```
   Subject: [DECISÃO] Refatoração de UserManager
   
   Decidi APROVAR a refatoração do UserManager proposta pela análise.
   
   Razões:
   - Performance melhora 25x
   - Segurança: 3 vulnerabilidades resolvidas
   - Testabilidade: 20% → 85% cobertura
   
   Timeline: Próximo sprint
   Effort: 6-9 dias
   Risco: Médio (mitigável)
   
   Próximos passos:
   1. Refinement meeting hoje 14:00
   2. Planning no sprint seguinte
   3. Start em segunda-feira
   
   Questões? Vem conversar.
   ```

2. **Documente em ADR (Architecture Decision Record)**
   ```
   # ADR-001: Refatoração de UserManager
   
   ## Status
   APROVADO em 21 de maio de 2025
   
   ## Contexto
   [Resumo breve do problema]
   
   ## Decisão
   Refatorar UserManager em 3 classes separadas.
   
   ## Consequências
   - Positivas: Performance +25x, Segurança +100%
   - Negativas: 6-9 dias de esforço
   - Riscos: Regressão 30%, Incompatibilidade 40%
   
   ## Aprovação
   Responsável: [Nome]
   Data: 2025-05-21
   ```

3. **Update wiki/docs**
   - Adicione link para ADR
   - Adicione ao roadmap
   - Agende no sprint

### Fase 5: Acompanhar (ongoing)

1. **Daily Sync**
   - [ ] Progresso no caminho?
   - [ ] Riscos aparecendo?
   - [ ] Precisa de ajuda?

2. **Validação Intermediate**
   - [ ] Code review passando?
   - [ ] Testes cobrindo?
   - [ ] Performance benchmark ok?

3. **Approval Final**
   - [ ] Staging validation completo?
   - [ ] Security scanning passou?
   - [ ] Ready para canary deployment?

## Situações Especiais

### Se Risco Aumentar Durante Implementação

```
Ação 1: Pause implementação
Ação 2: Reavalie riscos com team
Ação 3: Tome nova decisão:
  [ ] Continuar mesmo com risco aumentado
  [ ] Reduzir escopo
  [ ] Parar e documentar razão
  [ ] Pedir extensão de deadline
```

### Se Requirementos de Negócio Mudarem

```
Ação 1: Avalie impacto na refatoração
Ação 2: Consulte PO (Product Owner)
Ação 3: Tome nova decisão:
  [ ] Adaptar refatoração ao novo requisito
  [ ] Pausar refatoração até depois
  [ ] Cancelar refatoração
```

### Se Time Reportar Dificuldades

```
Ação 1: Ouça o problema específico
Ação 2: Consulte se é:
  [ ] Problema de conhecimento (treinamento)
  [ ] Problema de recursos (mais pessoas)
  [ ] Problema de timing (estender deadline)
  [ ] Problema de escopo (reduzir)
Ação 3: Ajuste plano conforme necessário
```

## Rastreabilidade e Auditoria

Toda decisão deve ser rastreada:

```
ID: LIR-20250521-001
Módulo: UserManagement
Tipo: Refatoração
Responsável: [Nome]
Data: 2025-05-21
Decisão: ✅ APROVADO
Justificativa: Performance +25x, Security +100%

Histórico:
  21/05 - Análise gerada
  21/05 - Revisado por Tech Lead
  21/05 - APROVADO
  23/05 - Started implementação
  30/05 - In staging
  02/06 - Deployed em produção
  
Status: ✅ CONCLUÍDO
```

## Métricas de Decisão

Rastreie decisões para aprender:

```
Total de análises: 50
  ├─ Aprovadas: 35 (70%)
  ├─ Rejeitadas: 5 (10%)
  ├─ Ajustadas: 10 (20%)

Taxa de Sucesso (aprovadas que deram certo): 91%
Taxa de Regressão (bugs em implementação): 4%
Tempo Médio até Decisão: 8 dias
Tempo Médio até Deploy: 21 dias
```

## Treinamento para Responsáveis

Antes de usar este sistema, responsáveis técnicos devem:

- [ ] Ler todo o copilot-instructions.md
- [ ] Ler todos os agents e skills
- [ ] Fazer 1 análise completa com mentoria
- [ ] Passar em quiz de 10 questões
- [ ] Ser designado como "Decision Authority"

## Contato e Escalação

### Para Dúvidas Técnicas
```
Pergunta: "Entendo o diagrama UML?"
Resposta: Converse com @architecture-reviewer
```

### Para Dúvidas de Risco
```
Pergunta: "Este risco é aceitável?"
Resposta: Converse com CTO/Tech Lead + Security
```

### Para Dúvidas de Timeline
```
Pergunta: "Temos tempo para fazer isso?"
Resposta: Converse com Product Owner + Sprint Lead
```

### Para Escalação de Urgência
```
Vulnerabilidade crítica? 
  → @security-auditor (24h turnaround)
Bug que causa crash?
  → @bug-hunter (4h turnaround)
Performance problemática?
  → @analysis (48h turnaround)
```

---

**Última atualização**: 2025-05-21  
**Versão**: 1.0  
**Status**: ✅ Production Ready

**Princípio Central**: A IA assiste. O humano decide.
