---
name: detect-vulnerabilities
description: "Habilidade de detectar vulnerabilidades de segurança. Localiza SQL Injection, XSS, SSRF, CSRF, secrets, OWASP Top 10, unsafe deserialization com CVSS scores."
---

# Skill: detect-vulnerabilities

## Quando Usar

- Auditoria de segurança
- Revisão de código sensível
- Pós-incidente investigation
- Compliance scanning

## Entradas

```yaml
componente: string      # Arquivo, classe ou módulo (obrigatório)
tipo_vuln: string       # injection | xss | ssrf | csrf | auth | secrets | owasp | all
cvss_minimo: float      # 4.0 = MEDIUM, 7.0 = HIGH, 9.0 = CRITICAL
contexto: string        # Contexto adicional
```

## Tipos de Vulnerabilidades

### SQL Injection (OWASP #3)
- Concatenação direta em queries
- Parâmetros não-sanitizados
- CVSS: 8.0-9.8 (ALTO-CRÍTICO)

### XSS (OWASP #7)
- Reflected XSS
- Stored XSS
- DOM XSS
- CVSS: 6.1-7.5 (MÉDIO-ALTO)

### SSRF (OWASP #10)
- URLs não-validadas
- Redirect chains
- CVSS: 8.0-8.6 (ALTO)

### Broken Authentication (OWASP #2)
- Weak password policies
- Missing MFA
- Session token issues
- CVSS: 7.0-8.0 (ALTO)

### Secrets Expostos
- Credentials em código
- API keys em arquivos
- Database passwords
- CVSS: 7.0-9.0 (ALTO-CRÍTICO)

## Saída Esperada

```markdown
# SECURITY AUDIT: [Componente]

## Resumo
- [N] vulnerabilidades encontradas
- CVSS Máximo: [9.8]
- Status: ⚠️ REQUER AÇÃO

## Vulnerabilidades Críticas (CVSS 9.0+)

### CVE-001: SQL Injection
- **CVSS**: 9.8 (CRITICAL)
- **CWE**: CWE-89
- **Localização**: UserRepository.cs:247
- **Código Vulnerável**:
  ```csharp
  string query = $"SELECT * FROM Users WHERE email = '{input}'";
  ```
- **Remediação**:
  ```csharp
  cmd.Parameters.AddWithValue("@email", input);
  ```

## OWASP Top 10 Mapping
| # | Categoria | Status | CVSS |
|---|-----------|--------|------|
| 1 | Broken AC | FOUND | 8.2 |
| 3 | Injection | FOUND | 9.8 |
| 5 | AuthN Fail | FOUND | 7.5 |

## Pacotes Vulneráveis
[Lista de dependências com CVEs]

## Recomendações Prioritárias
1. [ ] Corrigir SQL Injection (CRÍTICO)
2. [ ] Revogar secrets expostos
3. [ ] Atualizar dependências
4. [ ] Implementar WAF
5. [ ] Security testing contínuo
```

## Garantias

✔ Detecta OWASP Top 10  
✔ CVSS scores precisos  
✔ Identifica secrets expostos  
✔ Mapeia CVEs em dependências  
✔ Fornece remediação específica  

---

**Status**: ✅ Production Ready  
**Confidencialidade**: ALTA
