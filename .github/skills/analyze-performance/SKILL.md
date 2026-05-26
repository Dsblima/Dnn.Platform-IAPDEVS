---
name: analyze-performance
description: "Habilidade de detectar gargalos de performance. Localiza N+1 queries, loops ineficientes, I/O bloqueante, vazamento de memória e código não-escalável."
---

# Skill: analyze-performance

## Quando Usar

- Investigação de performance
- Code review para escalabilidade
- Análise de testes de carga
- Otimização de críticos path

## Entradas

```yaml
componente: string      # Arquivo, classe ou módulo (obrigatório)
tipo_perf: string       # n+1 | loops | io | memory | all
baseline: string        # Métrica de baseline para comparação
contexto: string        # Contexto adicional
```

## Tipos de Problemas

### N+1 Queries
- 1 query + N queries em loop
- Impacto: Latência exponencial
- Severidade: ALTA

### Loops Ineficientes
- Busca linear em grandes coleções
- Conversões repetidas
- String concatenation em loops
- Severidade: MÉDIA

### I/O Bloqueante
- Operações síncronas em async context
- Wait() em tasks
- Sem paralelização
- Severidade: ALTA

### Memory Leaks
- Recursos não dispostos
- Event handlers não removidos
- Collections crescendo indefinidamente
- Severidade: ALTA

### Escalabilidade
- Linear complexity em operações críticas
- Locks contention
- Bottlenecks centralizados
- Severidade: MÉDIA-ALTA

## Saída Esperada

```markdown
# ANÁLISE DE PERFORMANCE: [Componente]

## Gargalos Encontrados

### 1. N+1 Query Problem
- **Localização**: UserService.cs:145
- **Severidade**: ALTA
- **Problema**:
  ```csharp
  var users = _db.Users.ToList();  // Query 1
  foreach (var user in users) {
      var roles = _db.Roles.Where(r => r.UserId == user.Id).ToList();  // Query N
  }
  ```
- **Impacto**: 1001 queries para 1000 usuários
- **Tempo**: 5 segundos (esperado: 200ms)
- **Correção**:
  ```csharp
  var users = _db.Users.Include(u => u.Roles).ToList();  // Query 1
  ```
- **Ganho**: -99% queries, 25x mais rápido

### 2. Memory Leak
- **Localização**: AuthenticationService.cs:78
- **Severidade**: ALTA
- **Problema**: Event handler não removido
- **Solução**: Implementar IDisposable

## 📊 Métricas

| Métrica | Antes | Depois | Melhoria |
|---------|-------|--------|----------|
| Queries DB | 1001 | 1 | -99.9% |
| Tempo Resposta | 5s | 200ms | -96% |
| Memory/Request | 50MB | 5MB | -90% |
| CPU | 85% | 20% | -76% |
| Escalabilidade | 100 req/s | 10000 req/s | +100x |

## 🎯 Recomendações
1. [ ] Implementar eager loading
2. [ ] Usar async/await
3. [ ] Connection pooling
4. [ ] Caching strategy
```

## Garantias

✔ Detecta N+1 queries  
✔ Identifica loops ineficientes  
✔ Localiza I/O bloqueante  
✔ Encontra memory leaks  
✔ Quantifica impacto  
✔ Fornece otimizações específicas  

---

**Status**: ✅ Production Ready
