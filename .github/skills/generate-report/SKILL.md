---
name: generate-report
description: "Habilidade de gerar relatórios técnicos consolidados. Organiza achados, cria sumários executivos, e fornece documentação estruturada."
---

# Skill: generate-report

## Quando Usar

- Consolidar múltiplas análises
- Criar documentação para stakeholders
- Preparação de ADRs (Architecture Decision Records)
- Relatórios para compliance/auditoria

## Entradas

```yaml
titulo: string          # Título do relatório (obrigatório)
modulo: string          # Módulo analisado
achados: object[]       # Achados de múltiplas análises
formato: string         # html | markdown | pdf
publico: string         # technical | executive | security
contexto: string        # Contexto adicional
```

## Estrutura do Relatório

### 1. Capa
- Título
- Módulo/Componente
- Data
- Autores/Tools
- Status

### 2. Resumo Executivo (Executivos)
- 3-5 achados principais
- Risco geral
- Recomendação top-1

### 3. Índice
- Navegação estruturada

### 4. Sumário Técnico
- Escopo
- Metodologia
- Restrições

### 5. Achados Organizados
- Por categoria (Bugs, Security, Performance, etc)
- Por severidade
- Com evidências

### 6. Análise Arquitetural
- Diagrama UML
- Métricas
- Problemas de design

### 7. Recomendações Prioritárias
- Top 5 ações
- Esforço x Impacto
- Timeline sugerido

### 8. Apêndices
- Código analisado
- Dados brutos
- Referências

## Saída Esperada (Markdown)

```markdown
# RELATÓRIO TÉCNICO
## Investigação de Código Legado: UserManagement Module

---

## 📋 INFORMAÇÕES DO RELATÓRIO

| Campo | Valor |
|-------|-------|
| **Titulo** | Investigação Completa: UserManagement Module |
| **Módulo** | DNN.Platform / UserManagement |
| **Data** | 2025-05-21 |
| **Analisado Por** | GitHub Copilot Legacy Investigation System |
| **Status** | ✅ Análise Completa |
| **Confidencialidade** | INTERNO |

---

## 🎯 RESUMO EXECUTIVO (Para Executivos)

### Achados Principais

1. **3 Vulnerabilidades Críticas** (CVSS 9.0+)
   - SQL Injection em UserRepository
   - Secrets expostos em arquivo de config
   - Missing authentication em 2 endpoints
   - **Ação**: Corrigir em 24 horas

2. **God Class Detectada** (850 linhas)
   - UserManager: 23 métodos, 4 responsabilidades
   - Impacto: -40% produtividade, testes ausentes
   - **Ação**: Refatorar em próximo sprint

3. **Performance Crítica**
   - N+1 queries em fluxo crítico
   - Resposta: 5 segundos (esperado: 200ms)
   - **Ação**: Otimizar queries + caching

### Recomendação Principal
**🔴 BLOQUEANTE**: Corrigir vulnerabilidades HOJE
**🟡 URGENTE**: Refatorar UserManager próximo sprint
**🟢 IMPORTANTE**: Otimizar performance (roadmap)

---

## 📊 RESUMO TÉCNICO

### Escopo
- Módulo: UserManagement
- Arquivos: 7 (45KB código)
- Linguagem: C# / .NET Framework
- Framework: ASP.NET MVC

### Metodologia
1. Análise estática completa
2. Diagrama UML gerado
3. Detecção de bugs/vulnerabilidades
4. Avaliação arquitetural
5. Comparação antes/depois (propostas)

### Restrições
- Sem acesso ao ambiente de staging
- Sem testes de carga executados
- Análise limitada a código-fonte

---

## 🔴 ACHADOS CRÍTICOS (BLOQUEANTES)

### 1. SQL Injection - CVSS 9.8 CRÍTICO
- **Localização**: UserRepository.cs:247
- **Problema**: 
  ```csharp
  string query = $"SELECT * FROM Users WHERE email = '{userInput}'";
  ```
- **Impacto**: Acesso a todos os usuários
- **Remediação**: Parameterized queries
- **Teste Sugerido**: Exploit com `' OR '1'='1`

### 2. Secrets Expostos - CVSS 8.2 ALTO
- **Localização**: appsettings.json (DB credentials)
- **Impacto**: Acesso direto ao banco
- **Remediação**: Usar Azure Key Vault
- **Timeline**: Hoje

### 3. Missing Authentication - CVSS 7.5 ALTO
- **Localização**: AdminController endpoints
- **Impacto**: Acesso não autorizado
- **Remediação**: Adicionar [Authorize] attribute

---

## 🟡 ACHADOS ALTOS (IMPORTANTES)

### God Class
- UserManager: 850 linhas
- Múltiplas responsabilidades
- Impacto: Difícil manter, testes ausentes
- Solução: Quebrar em 3 classes

### N+1 Queries
- Fluxo GetAllUsersWithRoles
- 1001 queries para 1000 usuários
- Performance: 5 segundos
- Solução: Include() + caching

### Missing DI
- Dependências hardcoded
- Testabilidade baixa
- Solução: Implementar IServiceProvider

---

## 📈 MÉTRICAS CONSOLIDADAS

| Métrica | Valor | Status |
|---------|-------|--------|
| Vulnerabilidades | 3 CRÍTICAS | 🔴 |
| Bugs Encontrados | 8 | 🟡 |
| Complexidade | 42 (Limite: 10) | 🔴 |
| Cobertura Testes | 20% | 🔴 |
| Acoplamento | ALTO | 🔴 |
| Coesão | BAIXA | 🔴 |

---

## 🎯 RECOMENDAÇÕES PRIORITÁRIAS

### Priority 1: Segurança (Hoje)
1. [ ] Corrigir SQL Injection
2. [ ] Mover secrets para Key Vault
3. [ ] Adicionar autenticação
4. **Timeline**: 24 horas

### Priority 2: Estabilidade (Próximo Sprint)
1. [ ] Refatorar UserManager
2. [ ] Implementar DI
3. [ ] Aumentar cobertura testes
4. **Timeline**: 5-7 dias
5. **Esforço**: 40 horas

### Priority 3: Performance (Roadmap)
1. [ ] Otimizar N+1 queries
2. [ ] Implementar caching
3. [ ] Async/await improvements
4. **Timeline**: 2-3 sprints
5. **Esforço**: 20 horas

---

## 📋 PRÓXIMOS PASSOS

- [ ] Aprovação de correções de segurança
- [ ] Scheduling de refatoração
- [ ] Setup de testes
- [ ] Planning de implementação
- [ ] Monitoramento pós-implementação

---

**Preparado por**: GitHub Copilot Legacy Investigation System
**Data**: 2025-05-21
**Versão**: 1.0
```

## Garantias

✔ Organiza achados logicamente  
✔ Cria sumários executivos  
✔ Múltiplos públicos (técnico/executivo/security)  
✔ Recomendações prioritárias  
✔ Estrutura padrão (ISO compliant)  

---

**Status**: ✅ Production Ready
