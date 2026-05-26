---
name: analyze-dependencies
description: "Habilidade de mapear e analisar dependências internas, externas e transitivas. Detecta circular dependencies, bottlenecks e impactos de mudanças."
---

# Skill: analyze-dependencies

## Quando Usar

- Mapear dependências internas (between classes/modules)
- Mapear dependências externas (third-party packages)
- Detectar circular dependencies
- Entender impacto de mudanças
- Validar arquitetura

## Entradas

```yaml
componente: string      # Classe, arquivo ou módulo (obrigatório)
profundidade: string    # 1 | 2 | 3 (níveis)
tipo: string            # internal | external | all
detectar_ciclos: bool   # true (default)
```

## Processo

1. **Localizar Componente** - Encontrar arquivo/classe
2. **Extrair Referências** - Todas as dependências
3. **Classificar** - Internas vs externas
4. **Detectar Ciclos** - Dependências circulares
5. **Mapear Transitivas** - Cadeias de dependências
6. **Calcular Impacto** - Quem é afetado por mudanças

## Saída Esperada

```markdown
# ANÁLISE DE DEPENDÊNCIAS: [Componente]

## 📊 Grafo de Dependências

```
UserService
    ├─→ IUserRepository (interface) ✓
    ├─→ IUserValidator (interface) ✓
    ├─→ ILogger (interface) ✓
    ├─→ NotificationService
    │   ├─→ IEmailService (interface) ✓
    │   └─→ ITemplateEngine
    │       └─→ TemplateEngine
    └─→ DbContext
        └─→ (System namespace)

DependênciasExternas:
    ├─ Microsoft.Extensions.Logging 
    ├─ System.Data.SqlClient
    └─ Newtonsoft.Json
```

## 📈 Métricas

| Métrica | Valor | Avaliação |
|---------|-------|-----------|
| Dependências Internas | 3 | ✓ OK |
| Dependências Externas | 3 | ✓ Baixo |
| Profundidade Máxima | 3 | ⚠️ Médio |
| **Ciclos Encontrados** | 0 | ✓ BOAS |
| Complexidade Fan-out | 4 | ✓ OK |

## 🔴 Ciclos Encontrados: 0

✓ Sem circular dependencies

## 🟡 Dependências Transitivas Longas

1. **UserService** → NotificationService → TemplateEngine (3 níveis)
   - Risco: Mudança em TemplateEngine afeta UserService indiretamente
   - Mitigação: Encapsular melhor

## 🟢 Dependências Bem Estruturadas

- ✓ UserService → IUserRepository (interface - OK)
- ✓ UserService → ILogger (interface - OK)
- ✓ IUserValidator implementada (abstração - OK)

## 📦 Pacotes Externos Críticos

| Pacote | Versão | Risco | Atualização |
|--------|--------|-------|------------|
| System.Data.SqlClient | 4.8.1 | LOW | ✓ Atual |
| Newtonsoft.Json | 12.0.1 | ⚠️ MÉDIO | ⚠️ Desatualizado |
| Microsoft.Extensions.* | 3.1 | ⚠️ MÉDIO | ⚠️ Legado |

**Ação**: Atualizar Newtonsoft.Json para 13.x

## 💭 Análise de Impacto

### Se refatorar UserService:
- Afetados: 8 classes (diretas + indiretas)
- Esforço: Médio
- Risco: Baixo (bem isolado com interfaces)

### Se atualizar IUserRepository:
- Afetados: 3 classes (diretas)
- Esforço: Pequeno
- Risco: Baixo (breaking change na interface)

### Se atualizar Newtonsoft.Json:
- Afetados: 15+ classes (transitive)
- Esforço: Grande
- Risco: Médio (breaking changes possíveis)
```

## Exemplos

### Exemplo 1: Análise Completa
```
@skill-analyze-dependencies
Componente: UserService
Profundidade: 3
Tipo: all
Detectar ciclos: true
```

### Exemplo 2: Apenas Internas
```
@skill-analyze-dependencies
Componente: Admin Module
Profundidade: 2
Tipo: internal
```

## Garantias

✔ Mapeia todas as dependências  
✔ Detecta ciclos de dependência  
✔ Identifica impacto de mudanças  
✔ Classifica por risco  
✔ Avalia obsolescência de packages  

---

**Status**: ✅ Production Ready
