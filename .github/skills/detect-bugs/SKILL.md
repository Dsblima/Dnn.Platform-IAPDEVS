---
name: detect-bugs
description: "Habilidade de detectar bugs. Localiza null references, race conditions, error handling inadequado, lógica problemática e memory leaks."
---

# Skill: detect-bugs

## Quando Usar

- Auditar código em busca de bugs
- Investigar comportamento inesperado
- Validação após mudanças
- Code review automático

## Entradas

```yaml
componente: string      # Arquivo, classe ou módulo (obrigatório)
tipo_bug: string        # null | race | error | logic | memory | all
severidade_minima: string # critical | high | medium | low
contexto: string        # Contexto adicional
```

## Processo

1. Localizar código-alvo
2. Análise estática para padrões de bug
3. Classificar por severidade
4. Fornecer evidências e stack trace provável
5. Sugerir correção

## Tipos de Bugs Detectados

### Null References
- Acesso a object.Property sem null check
- Método chamado em null
- Cast sem validação

### Race Conditions
- Static fields não-sincronizados
- Concurrent modifications
- Missing locks

### Error Handling
- Empty catch blocks
- Exceções engolidas
- Missing null checks

### Lógica Problemática
- Condições impossíveis
- Off-by-one errors
- Type mismatches

### Memory Leaks
- Recursos não dispostos
- Event handlers não removidos
- Circular references em GC

## Saída Esperada

```markdown
# BUG REPORT: [Componente]

## Resumo
- [N] bugs encontrados
- Severidade máxima: [CRITICAL/HIGH]
- Risco: ALTO

## Bugs Críticos

### Bug 1: Null Reference Exception
- **Localização**: UserRepository.cs:247
- **Severidade**: CRITICAL
- **Problema**: user.Email.ToLower() sem validação
- **Evidência**:
  ```csharp
  var user = await _db.Users.FirstOrDefaultAsync(u => u.Id == id);
  if (user != null) {
      string email = user.Email.ToLower();  // ← BUG: user pode ser null
  }
  ```
- **Impacto**: NullReferenceException se user não encontrado
- **Correção**:
  ```csharp
  var user = await _db.Users.FirstOrDefaultAsync(u => u.Id == id);
  if (user?.Email != null) {
      string email = user.Email.ToLower();
  }
  ```

## Recomendações
1. [ ] Corrigir todos os bugs CRITICAL
2. [ ] Adicionar unit tests
3. [ ] Code review
```

## Garantias

✔ Detecta null references  
✔ Identifica race conditions  
✔ Avalia error handling  
✔ Fornece código problemático + correção  
✔ Classifica por severidade  

---

**Status**: ✅ Production Ready
