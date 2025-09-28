# 📚 Guia Passo a Passo: Como Publicar no GitHub

## 🎯 Tutorial Completo: Do Zero ao Repositório Online

### 📋 O que você vai precisar:
- ✅ Conta no GitHub (criar em github.com se não tiver)
- ✅ Git instalado no computador
- ✅ Projeto Java completo (códigos fornecidos)
- ✅ 30 minutos de tempo

---

## 🚀 ETAPA 1: Preparando o Ambiente Local

### 1.1 Criar a Estrutura do Projeto
```
📁 aws-step-functions-workflow/
├── 📄 pom.xml
├── 📄 README.md  
├── 📁 src/
│   └── 📁 main/
│       └── 📁 java/
│           └── 📁 com/
│               └── 📁 dio/
│                   └── 📁 stepfunctions/
│                       └── 📄 StepFunctionsWorkflowManager.java
├── 📁 images/ (criar pasta vazia para capturas)
└── 📄 .gitignore
```

### 1.2 Criar os Arquivos
1. **Crie uma pasta** chamada `aws-step-functions-workflow`
2. **Copie o código Java** para `src/main/java/com/dio/stepfunctions/StepFunctionsWorkflowManager.java`
3. **Copie o pom.xml** para a raiz do projeto
4. **Copie o README.md** para a raiz do projeto
5. **Crie o arquivo .gitignore** com o conteúdo:
```
target/
*.class
*.jar
.DS_Store
*.log
.idea/
*.iml
```

---

## 🌐 ETAPA 2: Criando Repositório no GitHub

### 2.1 Acessar GitHub
1. **Abra** seu navegador
2. **Vá para** github.com
3. **Faça login** na sua conta

### 2.2 Criar Novo Repositório
1. **Clique** no botão verde **"New"** (lado esquerdo)
   - OU clique no **"+"** no canto superior direito → **"New repository"**

2. **Preencha as informações:**
   ```
   📝 Repository name: aws-step-functions-workflow
   📝 Description: Desafio DIO - Workflows automatizados com AWS Step Functions em Java
   🔘 Public (selecionar)
   ❌ NÃO marcar "Add a README file" (já temos um)
   ❌ NÃO marcar ".gitignore" (já temos um)
   ❌ NÃO escolher licença (por enquanto)
   ```

3. **Clique** em **"Create repository"**

### 2.3 Copiar URL do Repositório
- **Copie** a URL que aparece (formato: `https://github.com/seu-usuario/aws-step-functions-workflow.git`)
- **Guarde** essa URL, vamos usar ela!

---

## 💻 ETAPA 3: Configurando Git Local

### 3.1 Abrir Terminal/Prompt
- **Windows:** Abra o "Prompt de Comando" ou "PowerShell"
- **Mac/Linux:** Abra o "Terminal"

### 3.2 Navegar para a Pasta do Projeto
```bash
cd caminho/para/aws-step-functions-workflow
```

### 3.3 Configurar Git (primeira vez apenas)
```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@exemplo.com"
```

---

## 📤 ETAPA 4: Enviando Projeto para GitHub

### 4.1 Inicializar Repositório Git
```bash
git init
```
📌 *Isso transforma sua pasta em um repositório Git*

### 4.2 Adicionar Arquivos ao Controle de Versão
```bash
git add .
```
📌 *O ponto (.) adiciona todos os arquivos da pasta*

### 4.3 Fazer o Primeiro Commit
```bash
git commit -m "feat: implementação inicial do workflow AWS Step Functions"
```
📌 *Commit é como "salvar uma versão" do projeto*

### 4.4 Conectar com GitHub
```bash
git remote add origin https://github.com/seu-usuario/aws-step-functions-workflow.git
```
📌 *Substitua "seu-usuario" pelo seu username do GitHub*

### 4.5 Enviar para GitHub
```bash
git push -u origin main
```
📌 *Envia todos os arquivos para o repositório online*

---

## ✨ ETAPA 5: Verificando e Organizando

### 5.1 Verificar no GitHub
1. **Abra** seu repositório no GitHub
2. **Confira** se todos os arquivos estão lá:
   - ✅ README.md sendo exibido na página principal
   - ✅ Código Java na estrutura de pastas correta
   - ✅ pom.xml na raiz

### 5.2 Adicionar Capturas de Tela (Opcional)
1. **Tire prints** do console AWS, execução do código, etc.
2. **Salve** na pasta `images/`
3. **Adicione as imagens:**
```bash
git add images/
git commit -m "docs: adiciona capturas de tela do projeto"
git push
```

---

## 🎯 ETAPA 6: Entregando na DIO

### 6.1 Copiar Link do Repositório
- **URL do seu repositório:** `https://github.com/seu-usuario/aws-step-functions-workflow`

### 6.2 Entregar na Plataforma DIO
1. **Volte** para a página do desafio na DIO
2. **Clique** em **"Entregar Projeto"**
3. **Cole** a URL do seu repositório
4. **Adicione** uma descrição breve:
   ```
   Implementação completa de workflows automatizados com AWS Step Functions 
   usando Java. Projeto inclui criação de atividades, máquinas de estado, 
   execução de workflows e documentação técnica detalhada.
   ```
5. **Clique** em **"Entregar"**

---

## 🔄 COMANDOS DE MANUTENÇÃO

### Para Atualizações Futuras:
```bash
# Depois de fazer alterações nos arquivos:
git add .
git commit -m "descrição da alteração"
git push
```

### Para Ver Status do Git:
```bash
git status  # Mostra arquivos modificados
git log     # Mostra histórico de commits
```

---

## ❌ Problemas Comuns e Soluções

### "Git não é reconhecido"
- **Solução:** Instalar Git de git-scm.com e reiniciar terminal

### "Repository not found"
- **Solução:** Verificar se a URL está correta e repositório é público

### "Permission denied"
- **Solução:** Verificar credenciais do GitHub ou usar token de acesso

### Arquivos não aparecem no GitHub
- **Solução:** Verificar se executou `git add .` e `git push`

---

## 🎉 Checklist Final

Antes de entregar, confira:

- ✅ **Repositório público** no GitHub
- ✅ **README.md** bem formatado e informativo  
- ✅ **Código Java** funcionando e comentado
- ✅ **Estrutura de pastas** organizada
- ✅ **Arquivo pom.xml** com dependências corretas
- ✅ **Commits com mensagens** descritivas
- ✅ **Link do repositório** copiado para entregar na DIO

---

## 🆘 Precisa de Ajuda?

### Recursos Úteis:
- 📚 [Documentação Git](https://git-scm.com/docs)
- 🎥 [Tutorial GitHub (DIO)](https://github.com/digitalinnovationone/github-quickstart)
- 🔍 [GitHub Help](https://docs.github.com/)

### Em Caso de Dúvidas:
1. **Verifique** se seguiu cada passo exatamente
2. **Confira** se todas as URLs e nomes estão corretos
3. **Teste** os comandos um por vez
4. **Busque** ajuda na comunidade DIO

---

**🚀 Agora é só seguir o passo a passo e seu projeto estará no GitHub!**

*Lembre-se: este repositório servirá como portfólio para mostrar suas habilidades com AWS Step Functions e Java! 💼*