---
name: suggest-refactor
description: "Habilidade de sugerir refatorações específicas. Propõe mudanças com código antes/depois, risco explícito, e análise de impacto. NÃO aprova."
---

# Skill: suggest-refactor

## Quando Usar

- Propor refatorações específicas
- Documentar problemas e soluções
- Preparar para decisão humana
- Planejar sprints de refator

## Importante

✘ NÃO aprova refatoração  
✘ NÃO implementa mudanças  
✔ Sugere com evidência de risco  

## Entradas

```yaml
componente: string      # Classe, arquivo ou módulo (obrigatório)
tipo_refactor: string   # simplify | break-god | eliminate-duplication | 
                        # design-pattern | performance | all
risco_aceitavel: string # low | medium | high
```

## Tipos de Refatoração

### Simplify
- Reduzir complexidade ciclomática
- Shorter methods
- Fewer responsibilities

### Break God Class
- Quebrar em múltiplas classes
- Aplicar SRP
- Extract responsabilidades

### Eliminate Duplication
- Extract common code
- DRY principle
- Reusable utilities

### Design Pattern
- Aplicar padrões (Strategy, Factory, etc)
- Melhorar design
- Mais flexible

### Performance
- Otimizar queries
- Cache strategy
- Async improvements

## Saída Esperada

```markdown
# SUGESTÃO DE REFATORAÇÃO: [Componente]

## 📋 Proposta
- **Título**: Break UserManager into 3 classes
- **Tipo**: break-god
- **Esforço**: 3-5 dias
- **Risco**: MEDIUM

---

## 🔴 ANTES

### Código Problemático
\`\`\`csharp
public class UserManager
{
    public async Task<User> AuthenticateAsync(string email, string pwd) { ... } // 30 linhas
    public async Task<User> GetUserAsync(int id) { ... } // 10 linhas
    public async Task SaveUserAsync(User user) { ... } // 15 linhas
    public async Task DeleteUserAsync(int id) { ... } // 5 linhas
    public bool ValidateEmail(string email) { ... } // 10 linhas
    public bool ValidatePassword(string pwd) { ... } // 8 linhas
    public string HashPassword(string pwd) { ... } // 5 linhas
    // ... 16 more methods
}
\`\`\`

### Problemas
- 850 linhas em 1 classe
- 23 métodos
- Complexidade: 42
- 4+ responsabilidades
- Difícil testar
- Difícil entender

### Impactos Negativos
- [ ] Manutenção lenta (-40% produtividade)
- [ ] Testes ausentes (20% cobertura)
- [ ] Difícil fazer mudanças
- [ ] Reuso de código baixo

---

## 🟢 DEPOIS

### Código Refatorado
\`\`\`csharp
// Autenticação separada
public class AuthenticationService
{
    private readonly IUserRepository _repo;
    private readonly IPasswordHasher _hasher;
    
    public async Task<Token> AuthenticateAsync(string email, string pwd)
    {
        var user = await _repo.GetByEmailAsync(email);
        if (user == null || !_hasher.Verify(pwd, user.PasswordHash))
            return null;
        return new TokenGenerator().Generate(user);
    }
}

// Validação separada
public class UserValidator
{
    public bool ValidateEmail(string email) { ... }
    public bool ValidatePassword(string pwd) { ... }
}

// Repository separado
public class UserRepository : IUserRepository
{
    public async Task<User> GetAsync(int id) { ... }
    public async Task SaveAsync(User user) { ... }
    public async Task DeleteAsync(int id) { ... }
}
\`\`\`

### Ganhos Esperados
- [ ] -78% linhas por classe
- [ ] -74% métodos por classe
- [ ] -81% complexidade
- [ ] +65% cobertura de testes
- [ ] +40% velocidade desenvolvimento

---

## ⚠️ RISCO

### Severidade: MEDIUM

#### Risco de Regressão (30%)
- **Mitigação**: 100% cobertura de testes + staging tests
- **Plano B**: Feature flag para rollback

#### Risco de Compatibilidade (40%)
- **Mitigação**: Wrapper por 2 releases
- **Plano B**: Deprecation warnings

#### Risco de Esforço (20%)
- **Estimativa**: 3-5 dias
- **Mitigação**: Pair programming
- **Plano B**: Escopo reduzido

---

## 📊 COMPARAÇÃO

| Dimensão | Antes | Depois | Melhoria |
|----------|-------|--------|----------|
| Linhas/Classe | 850 | 180 | -78% |
| Métodos/Classe | 23 | 6 | -74% |
| Complexidade | 42 | 8 | -81% |
| Cobertura Testes | 20% | 85% | +65% |
| Testabilidade | Baixa | Alta | +300% |

---

## ✅ PLANO DE IMPLEMENTAÇÃO

### Fase 1: Preparação
1. [ ] Code review da proposta
2. [ ] Criar branch de feature
3. [ ] Setup testes (TDD)

### Fase 2: Implementação (2-3 dias)
1. [ ] Extract AuthenticationService
2. [ ] Extract UserValidator
3. [ ] Refactor UserRepository
4. [ ] Update dependencies

### Fase 3: Validação (1 dia)
1. [ ] Testes unitários
2. [ ] Testes de integração
3. [ ] Code review

### Fase 4: Deployment (1 dia)
1. [ ] Staging
2. [ ] Canary (5% tráfego)
3. [ ] Full rollout
4. [ ] Monitoramento

---

## 🎯 QUESTÕES PARA DECISÃO HUMANA

1. [ ] Entendeu o problema?
2. [ ] Concorda com a análise?
3. [ ] Risco é aceitável?
4. [ ] Benefício justifica esforço?
5. [ ] Impacto em outros módulos ok?
6. [ ] Testes cobrirão mudança?
7. [ ] Documentação será atualizada?
8. [ ] Pode reverter se necessário?
9. [ ] Equipe consegue executar?
10. [ ] Próximos passos claros?

---

**IMPORTANTE**: Esta skill NÃO APROVA a refatoração.
Decisão final pertence ao responsável técnico.
```

## Garantias

✔ Sempre documenta risco explicitamente  
✔ Sempre fornece ANTES/DEPOIS de código  
✔ Sempre compara métricas  
✔ Sempre deixa claro que NÃO aprova  
✔ Nunca implementa mudanças  

---

**Status**: ✅ Production Ready
