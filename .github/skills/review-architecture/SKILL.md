---
name: review-architecture
description: "Habilidade de avaliar qualidade arquitetural. Avalia escalabilidade, testabilidade, manutenibilidade, SOLID, padrões de design, acoplamento e coesão."
---

# Skill: review-architecture

## Quando Usar

- Revisão arquitetural de componentes
- Validação de design patterns
- Avaliação de escalabilidade
- Decision records (ADR)

## Entradas

```yaml
modulo: string          # Módulo/componente (obrigatório)
foco: string[]          # ["scalability", "testability", "maintainability", "patterns"]
baseline: string        # Arquitetura de referência (opcional)
contexto: string        # Contexto adicional
```

## Dimensões Avaliadas

### Escalabilidade (0-10)
- Pode crescer com mais usuários?
- Pode distribuir across servers?
- Bottlenecks identificados?

### Testabilidade (0-10)
- Fácil de testar isoladamente?
- Injeção de dependência?
- Mock-friendly design?

### Manutenibilidade (0-10)
- Fácil entender código?
- Fácil fazer mudanças?
- SOLID principles seguidos?

### Flexibilidade (0-10)
- Fácil adicionar features?
- Fácil substituir componentes?
- Open/Closed principle?

## Saída Esperada

```markdown
# REVISÃO ARQUITETURAL: [Módulo]

## 🎯 Scores

| Dimensão | Score | Status |
|----------|-------|--------|
| **Escalabilidade** | 4/10 | ⚠️ RUIM |
| **Testabilidade** | 3/10 | ⚠️ CRÍTICO |
| **Manutenibilidade** | 4/10 | ⚠️ RUIM |
| **Flexibilidade** | 5/10 | ⚠️ MÉDIO |
| **PONTUAÇÃO GERAL** | **4/10** | **REFATOR RECOMENDADO** |

## 🔍 Análise Detalhada

### Escalabilidade: 4/10 ⚠️
**Problemas**:
- God class (UserManager)
- Sem cache strategy
- Tight coupling a DB
- Sem async/await

**Recomendações**:
- [ ] Implementar caching
- [ ] Async all the way
- [ ] Query optimization (include, eager loading)
- [ ] Read replicas para queries

### Testabilidade: 3/10 ⚠️ CRÍTICO
**Problemas**:
- Muitas dependências concretas
- Sem interface para DB
- Static dependencies

**Recomendações**:
- [ ] Injetar todas as dependências
- [ ] Criar interfaces
- [ ] Usar DI container

### Manutenibilidade: 4/10 ⚠️
**Problemas**:
- Código duplicado
- Métodos muito longos
- Baixa coesão

**Recomendações**:
- [ ] Extract common logic
- [ ] Refactor long methods
- [ ] Aumentar SRP

### SOLID Assessment

| Princípio | Status | Risco |
|-----------|--------|-------|
| **S**RP | ❌ | CRÍTICO - God class |
| **O**CP | ⚠️ | MÉDIO - Hard to extend |
| **L**SP | ✓ | OK |
| **I**SP | ❌ | ALTO - Fat interfaces |
| **D**IP | ⚠️ | MÉDIO - Concretes used |

## 🎯 Top 3 Propostas

### 1. Quebrar God Class (Impact: HIGH, Effort: HIGH)
- UserManager → 3 classes
- Escalabilidade: +40%
- Testabilidade: +60%

### 2. Implementar DI Container (Impact: MEDIUM, Effort: MEDIUM)
- Loose coupling
- Testabilidade: +50%

### 3. Async all the way (Impact: HIGH, Effort: MEDIUM)
- Performance: +80%
- Escalabilidade: +60%

## 📋 Recomendações Prioritárias
1. [ ] Quebrar God Class
2. [ ] Refactor para interfaces
3. [ ] Implementar async/await
4. [ ] Extract duplicação
5. [ ] Adicionar caching
```

## Garantias

✔ Avalia 4 dimensões arquiteturais  
✔ SOLID assessment  
✔ Identifica problemas específicos  
✔ Fornece recomendações prioritárias  
✔ Score comparável no tempo  

---

**Status**: ✅ Production Ready
