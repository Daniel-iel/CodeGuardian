# 🛡️ CodeGuardian - Agente de Code Review para GitHub Copilot

🌐 **Languages:** [English](README.md) | **Português (Brasil)**

Um agente especializado em **code review** para GitHub Copilot que realiza análise detalhada de código, verifica boas práticas, segurança (OWASP), padrões Clean Code e SOLID.

## 📋 Funcionalidades

- ✅ **Análise de Qualidade de Código** — Legibilidade, nomes, responsabilidade
- ✅ **Segurança (OWASP Top 10)** — Vulnerabilidades, validação de entrada, criptografia
- ✅ **Padrões de Design** — SOLID, Clean Code, DRY
- ✅ **Performance** — Detección de gargalos, N+1 queries, memory leaks
- ✅ **Tratamento de Erros** — Logging, tratamento de exceções
- ✅ **Pull Request Review** — Análise completa de PRs
- ✅ **Review de Branch** — Analisa múltiplos arquivos commitados

---

## 🚀 Instalação

### Passo 1: Abra o VS Code
Certifique-se de que você tem o GitHub Copilot instalado e ativado.

### Passo 2: Instale o Plugin via Command Palette
1. Pressione **`Ctrl + Shift + P`** para abrir o Command Palette
2. Digite: **`Chat: Install plugin from source`**
3. Selecione a opção que aparece

### Passo 3: Insira a URL do Repositório
Cole a seguinte URL no campo solicitado:
```
https://github.com/Daniel-iel/CodeGuardian.git
```

### Passo 4: Aguarde a Instalação
O VS Code fará o download e a instalação do agente. Você verá uma mensagem de confirmação quando concluir.

### ✅ Pronto!
O agente **Code Reviewer** agora está disponível no GitHub Copilot Chat.

---

## ❌ Desinstalação

Caso queira remover o CodeGuardian do seu VS Code, siga estes passos:

### Passo 1: Abra o Menu de Plugins
1. Pressione **`Ctrl + Shift + P`** para abrir o Command Palette
2. Digite: **`Chat: plugins`**
3. Selecione a opção que aparece

### Passo 2: Localize o CodeGuardian
Na lista de plugins instalados, procure por **"Code Reviewer Agent"** ou **"code-reviewer"**.

### Passo 3: Desinstale
1. Clique no ícone de **engrenagem** ⚙️ ao lado do plugin
2. Selecione a opção **"Uninstall"**
3. Confirme a desinstalação quando solicitado

### ✅ Concluído!
O plugin foi removido com sucesso do seu VS Code.

---

## 💬 Como Usar - Exemplos de Prompts

### 1️⃣ Review de Um Arquivo

```
@CodeReviewer Faça um code review completo do arquivo src/services/userService.ts
```

### 2️⃣ Review de Um Trecho de Código

```
@CodeReviewer Revise este código verificar boas práticas e segurança:

```typescript
function getUserData(userId) {
  const query = "SELECT * FROM users WHERE id = " + userId;
  const result = db.execute(query);
  return result;
}
```
```

### 3️⃣ Review de Pull Request

```
@CodeReviewer Faça code review da PR que adiciona autenticação. Verifique:
- Segurança (OWASP)
- Padrões de código
- Tratamento de erros
```

### 4️⃣ **Review de Arquivos Commitados em Uma Branch (Recomendado)**

```
@CodeReviewer Faça code review de todos os arquivos commitados na branch 'feature/auth' comparado com 'main'. 
Analise:
- Qualidade e legibilidade
- Segurança (OWASP Top 10)
- Padrões SOLID e Clean Code
- Performance
- Tratamento de erros
```

**Ou de forma mais simples:**

```
@CodeReviewer Revise os arquivos da branch feature/novo-modulo. Quais são os principais problemas de segurança ou design?
```

### 5️⃣ Review Focado em Segurança

```
@CodeReviewer Este código tem vulnerabilidades de segurança?

```javascript
app.get('/user/:id', (req, res) => {
  const userId = req.params.id;
  const user = db.query(`SELECT * FROM users WHERE id = ${userId}`);
  res.json(user);
});
```
```

### 6️⃣ Review Focado em Performance

```
@CodeReviewer Analise este código e identifique problemas de performance:

```javascript
async function getAllUserPosts(userId) {
  const user = await db.query('SELECT * FROM users WHERE id = ?', [userId]);
  const posts = await db.query('SELECT * FROM posts WHERE user_id = ?', [userId]);
  
  for (let post of posts) {
    post.comments = await db.query('SELECT * FROM comments WHERE post_id = ?', [post.id]);
  }
  
  return { user, posts };
}
```
```

---

## 🔍 O Que o Code Reviewer Analisa

### Segurança (OWASP Top 10)
- ❌ SQL Injection, Command Injection
- ❌ Hardcoded secrets e credentials
- ❌ Controle de acesso inadequado
- ❌ Falhas de autenticação
- ❌ Misconfigurações de segurança

### Qualidade de Código
- ❌ Responsabilidade única (SRP)
- ❌ Duplicação de código (DRY)
- ❌ Nomes descritivos
- ❌ Funções muito longas
- ❌ Padrões de design

### Performance
- ⏱️ N+1 queries
- ⏱️ Loops aninhados desnecessários
- ⏱️ Memory leaks
- ⏱️ Operações síncronas custosas

### Tratamento de Erros
- 🚨 Erros tratados adequadamente
- 🚨 Mensagens de erro expõem dados sensíveis
- 🚨 Logging apropriado

---

## 📊 Estrutura do Feedback

O agente fornece feedback estruturado em:

```
✅ Pontos Positivos
⚠️  Sugestões de Melhoria
🚨 Problemas Críticos (bloqueadores)
📊 Métricas e Resumo
```

---

## 🛠️ Requisitos

- **GitHub Copilot** instalado e ativado
- **VS Code** 1.90.0 ou superior
- Conexão com internet

---

## 📝 Licença

Este projeto é mantido por [Daniel-iel](https://github.com/Daniel-iel).

---

## 🤝 Suporte

Encontrou um erro ou tem sugestões? [Abra uma issue](https://github.com/Daniel-iel/CodeGuardian/issues) no repositório.

---

**Desenvolvido para melhorar a qualidade de código através de code reviews especializados.** 🚀
