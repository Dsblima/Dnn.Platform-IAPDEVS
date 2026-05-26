---
name: compare-before-after
description: "Habilidade de comparar código antes/depois de refatoração. Avalia impacto em performance, segurança, legibilidade, testabilidade e acoplamento."
---

# Skill: compare-before-after

## Quando Usar

- Validar impacto de refatoração sugerida
- Quantificar ganhos
- Avaliar trade-offs
- Preparar métricas para apresentação

## Entradas

```yaml
componente_antes: string # Arquivo ou código antes (obrigatório)
componente_depois: string # Arquivo ou código depois (obrigatório)
metricas: string[]       # ["performance", "security", "readability", "testability", "coupling"]
contexto: string         # Contexto adicional
```

## Dimensões Comparadas

### Performance
- Tempo de execução
- Uso de memória
- Queries ao DB
- I/O operations

### Segurança
- Vulnerabilidades
- Injection risks
- Input validation
- Access control

### Legibilidade
- Linhas de código
- Complexidade ciclomática
- Métodos/classe
- Nomes variáveis

### Testabilidade
- Facilidade mockar
- Isolamento de unidades
- Cobertura potencial
- Speed de testes

### Acoplamento
- Dependências diretas
- Tight coupling
- Circular dependencies
- Fan-out complexity

## Saída Esperada

```markdown
# COMPARAÇÃO ANTES/DEPOIS: [Componente]

## 📊 RESUMO DE IMPACTO

| Dimensão | Antes | Depois | Melhoria | % |
|----------|-------|--------|----------|-----|
| **Performance** | Lento | Rápido | +80% | ✅ |
| **Segurança** | 3 vulns | 0 vulns | +100% | ✅ |
| **Legibilidade** | Ruim | Boa | +70% | ✅ |
| **Testabilidade** | Baixa | Alta | +65% | ✅ |
| **Acoplamento** | Alto | Baixo | -75% | ✅ |

## 🎯 IMPACTO DETALHADO

### Performance
```
ANTES:
  Tempo resposta: 5000ms (5s)
  Memória: 50MB por request
  Queries: 1001
  CPU: 85%

DEPOIS:
  Tempo resposta: 200ms ✅
  Memória: 5MB por request ✅
  Queries: 1 ✅
  CPU: 20% ✅

Melhoria: 25x mais rápido, 10x menos memória
```

### Segurança
```
ANTES:
  ❌ SQL Injection (CWE-89)
  ❌ Missing validation
  ❌ Secrets expostos
  Score CVSS: 9.8 (CRITICAL)

DEPOIS:
  ✅ Parameterized queries
  ✅ Input validation
  ✅ No hardcoded secrets
  Score CVSS: 0 (SAFE)

Melhoria: De CRÍTICO para SEGURO
```

### Legibilidade
```
ANTES:
  Linhas por método: 35
  Linhas por classe: 850
  Complexidade: 42
  Funções: 23

DEPOIS:
  Linhas por método: 8 ✅
  Linhas por classe: 150 ✅
  Complexidade: 6 ✅
  Funções: 5 ✅

Melhoria: -70% linhas, -85% complexidade
```

### Testabilidade
```
ANTES:
  Cobertura: 20%
  Mocks necessários: 8+
  Teste leva: 5s
  Fácil testar: NÃO

DEPOIS:
  Cobertura: 85% ✅
  Mocks necessários: 2 ✅
  Teste leva: 500ms ✅
  Fácil testar: SIM ✅

Melhoria: +65% cobertura, 10x mais rápido
```

### Acoplamento
```
ANTES:
  Dependências: 8
  Tight coupling: SIM
  Circular deps: 1
  Fan-out: 12

DEPOIS:
  Dependências: 2 ✅
  Tight coupling: NÃO ✅
  Circular deps: 0 ✅
  Fan-out: 3 ✅

Melhoria: -75% dependências
```

## ✅ BENEFÍCIOS REAIS

1. **Performance** (+80%)
   - Escalabilidade: +60%
   - Latência: -96%
   - Throughput: +100x

2. **Segurança** (+100%)
   - Vulnerabilidades: -100%
   - Risk score: De 9.8 para 0
   - Compliance: Compliant

3. **Manutenibilidade** (+70%)
   - Tempo debugging: -60%
   - Tempo features: -40%
   - Erros futuros: -80%

4. **Testabilidade** (+65%)
   - Cobertura: 20% → 85%
   - Velocidade testes: 10x mais rápido
   - Confiança: Aumenta

## ⚠️ TRADE-OFFS

### Esforço
- Implementação: 3-5 dias
- Testing: 2-3 dias
- Deployment: 1 dia
- **Total**: 6-9 dias

### Risco
- Regressão: 30% (mitigável com testes)
- Incompatibilidade: 40% (mitigável com wrapper)
- Esforço over: 20% (mitigável com pair programming)

### Impacto
- 2 módulos dependentes precisam atualizar
- 1 configuração externa pode quebrar
- 3 testes de integração precisam revisar

## 🎯 RECOMENDAÇÃO

**VALOR ENTREGUE > ESFORÇO REQUERIDO**

- Ganho de performance: 25x (significativo)
- Ganho de segurança: 100% (crítico)
- Investimento: 6-9 dias
- ROI: Muito alto (reduz futuros erros em 60%)

**RECOMENDAÇÃO: PROSSEGUIR COM REFATORAÇÃO**

Mas decisão final é do responsável técnico.

---

**Nota**: Comparação baseada em análise estática.
Validação final deve incluir testes de carga e staging.
```

## Garantias

✔ Compara 5+ dimensões  
✔ Quantifica impacto  
✔ Identifica trade-offs  
✔ Fornece métricas antes/depois  
✔ Recomendação sem aprovação  

---

**Status**: ✅ Production Ready
