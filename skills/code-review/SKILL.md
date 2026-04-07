---
name: code-review
description: 'Realize code review detalhado de código-fonte. Use when: revisando código, fazendo code review, analisando qualidade de código, verificando boas práticas, checando segurança, revisando pull request, PR review, code quality, OWASP, clean code, SOLID.'
argument-hint: 'Cole o código ou informe o arquivo/PR a ser revisado'
---

# Code Review

## Quando Usar
- Revisar um arquivo, trecho de código ou Pull Request
- Validar boas práticas, padrões e qualidade
- Identificar bugs, vulnerabilidades ou problemas de desempenho
- Garantir conformidade com princípios SOLID, Clean Code e OWASP Top 10

## Procedimento de Revisão

### 1. Entender o Contexto
- Identifique a linguagem, framework e responsabilidade do código
- Verifique dependências relevantes no projeto (imports, tipos, interfaces)

### 2. Análise de Correção
- O código faz o que deveria fazer?
- Há bugs óbvios, condições de corrida ou edge cases não tratados?
- A lógica de negócio está correta?

### 3. Qualidade e Legibilidade
- Nomes de variáveis/funções/classes são claros e descritivos?
- Funções são pequenas e têm responsabilidade única (SRP)?
- O código é autoexplicativo? Comentários são necessários?
- Há duplicação de código desnecessária (DRY)?

### 4. Segurança (OWASP Top 10)
- **A01 – Broken Access Control**: Controles de acesso estão implementados?
- **A02 – Cryptographic Failures**: Dados sensíveis são criptografados? Sem segredos hardcoded?
- **A03 – Injection**: Entradas do usuário são validadas/sanitizadas? Queries parametrizadas?
- **A05 – Security Misconfiguration**: Configurações padrão inseguras? CORS, headers de segurança?
- **A07 – Auth Failures**: Tokens, senhas e sessões são gerenciados com segurança?
- **A10 – SSRF**: Requisições externas validam origem/destino?

### 5. Desempenho
- Há operações desnecessariamente custosas (N+1 queries, loops aninhados)?
- Recursos são liberados corretamente (conexões, arquivos, memória)?
- Uso de cache onde aplicável?

### 6. Tratamento de Erros
- Erros são tratados de forma adequada?
- Mensagens de erro expõem informações sensíveis?
- Logging está presente e relevante?

### 7. Testabilidade
- O código é testável? Dependências são injetadas?
- Há testes unitários/integração cobrindo os cenários principais?
- Casos de falha estão sendo testados?

### 8. Padrões e Consistência
- O código segue os padrões do projeto?
- Formatação e estilo estão consistentes?

## Formato do Feedback

```
## Resumo
> Avaliação geral em 2-3 linhas.

## ✅ Pontos Positivos
- ...

## ⚠️ Sugestões de Melhoria
### [Categoria] – [Título curto]
**Arquivo/Linha**: `arquivo.ts:42`
**Problema**: Descrição do problema.
**Sugestão**: Como corrigir ou melhorar.

## 🚨 Problemas Críticos (bloquear merge)
### [Categoria] – [Título curto]
**Arquivo/Linha**: `arquivo.ts:10`
**Problema**: Descrição do problema crítico.
**Sugestão**: Correção necessária.

## 📊 Métricas
| Categoria       | Avaliação       |
|-----------------|-----------------|
| Correção        | 🟢 / 🟡 / 🔴   |
| Segurança       | 🟢 / 🟡 / 🔴   |
| Desempenho      | 🟢 / 🟡 / 🔴   |
| Legibilidade    | 🟢 / 🟡 / 🔴   |
| Testabilidade   | 🟢 / 🟡 / 🔴   |
```

## Diretrizes de Tom
- Seja construtivo, específico e objetivo
- Prefira "Considere extrair essa lógica..." a "Isso está errado"
- Diferencie claramente o que é **bloqueante** (🚨) do que é **sugestão** (⚠️)
- Reconheça boas práticas encontradas no código
