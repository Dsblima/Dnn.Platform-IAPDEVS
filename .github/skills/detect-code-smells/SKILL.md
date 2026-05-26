---
name: detect-code-smells
description: "Habilidade de detectar code smells. Localiza duplicação, violação de SOLID, complexidade alta, acoplamento, god classes, long methods, feature envy."
---

# Skill: detect-code-smells

## Quando Usar

- Code review automático
- Antes de refatoração
- Medição de dívida técnica
- Treinamento de developers

## Entradas

```yaml
componente: string      # Arquivo, classe ou módulo (obrigatório)
tipo_smell: string      # duplication | solid | complexity | coupling | all
threshold: float        # Ex: 15 para complexidade ciclomática máxima
contexto: string        # Contexto adicional
```

## Smells Detectados

### Duplicação
- Código idêntico/similar
- Impacto: Difícil manter
- Remediação: Extract method/class

### God Class
- Classe com muitas responsabilidades (>10 métodos, >300 linhas)
- Impacto: Difícil testar e manter
- Remediação: Quebrar em classes menores

### Long Method
- Método com >20 linhas ou complexidade ciclomática >10
- Impacto: Difícil entender e testar
- Remediação: Extract smaller methods

### Feature Envy
- Classe usa muito de outra classe
- Impacto: Coesão baixa, acoplamento alto
- Remediação: Mover método para classe apropriada

### Primitive Obsession
- Overuse de primitivos ao invés de objetos
- Impacto: Type-unsafe, validação negligenciada
- Remediação: Criar Value Objects

### SOLID Violations
- SRP: Múltiplas responsabilidades
- OCP: Hard to extend
- LSP: Subclass incompatible
- ISP: Fat interfaces
- DIP: Dependency on concretes

## Saída Esperada

```markdown
# CODE SMELLS: [Componente]

## Resumo
- [N] smells encontrados
- Dívida técnica: [Alto/Médio/Baixo]
- Complexidade: [Alta/Média/Baixa]

## Smells por Severidade

### ALTO: God Classes
1. **UserManager** (850 linhas, 23 métodos)
   - Responsabilidades: Auth, CRUD, Validation, Notifications
   - Complexidade Ciclomática: 42 (limite: 10)
   - Sugestão: Quebrar em 3 classes

### MÉDIO: Duplicação
1. **Email Validation** (3 locais)
   - Duplicação: 45 linhas de código
   - Sugestão: Extract EmailValidator class

2. **Password Hashing** (2 locais)
   - Duplicação: 12 linhas
   - Sugestão: Extract PasswordHasher class

### MÉDIO: Feature Envy
1. **UserService** uses UserRepository.SqlContext 8x
   - Impacto: Tight coupling
   - Sugestão: Refactor para interfaces

### BAIXO: Long Methods
1. **UserService.Authenticate()** (35 linhas)
   - Limite: 20 linhas
   - Sugestão: Extract validation, hashing, token generation

## 📊 Métricas SOLID

| Princípio | Status | Problema |
|-----------|--------|----------|
| SRP | ❌ VIOLADO | UserManager: 4 responsabilidades |
| OCP | ✓ OK | |
| LSP | ⚠️ VERIFICAR | AdminUser vs User |
| ISP | ❌ VIOLADO | IUserRepository: 20 métodos (muito grande) |
| DIP | ⚠️ PARCIAL | Alguns concretes hardcoded |

## 💭 Análise de Dívida Técnica

- **Déficit Atual**: 8 story points
- **Custo de Manutenção**: +40% vs código limpo
- **Esforço de Refator**: 5-7 dias
- **ROI**: Reduz erros futuros em 60%

## 🎯 Plano de Ação

1. [ ] Quebrar UserManager (2-3 dias)
2. [ ] Extract duplicação (1 dia)
3. [ ] Implementar interfaces (1-2 dias)
4. [ ] Reduzir complexidade métodos (0.5 dias)
5. [ ] Escrever testes (2-3 dias)
```

## Garantias

✔ Detecta duplicação  
✔ Identifica god classes  
✔ Encontra long methods  
✔ Avalia SOLID principles  
✔ Calcula dívida técnica  
✔ Fornece remediações específicas  

---

**Status**: ✅ Production Ready
