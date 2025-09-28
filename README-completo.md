# 🚀 Desafio DIO: Workflows Automatizados com AWS Step Functions em Java

![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![Step Functions](https://img.shields.io/badge/Step%20Functions-FF4B4B?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Maven](https://img.shields.io/badge/Apache%20Maven-C71A36?style=for-the-badge&logo=Apache%20Maven&logoColor=white)

## 📋 Sobre o Projeto

Este repositório contém a implementação prática do **Desafio de Projeto da DIO** sobre **Workflows Automatizados com AWS Step Functions**, desenvolvido em **Java** usando o AWS SDK 2.x. O projeto demonstra como orquestrar múltiplos serviços da AWS através de máquinas de estado visuais, implementando um workflow completo de processamento de pedidos.

### 🎯 Objetivos de Aprendizagem Alcançados

- ✅ **Aplicação prática** dos conceitos de AWS Step Functions
- ✅ **Documentação técnica** clara e estruturada
- ✅ **Uso do GitHub** como ferramenta de compartilhamento
- ✅ **Implementação em Java** com boas práticas de desenvolvimento
- ✅ **Integração de múltiplos serviços AWS** (Step Functions, IAM)

## 🛠️ Tecnologias Utilizadas

### Linguagens e Frameworks
- **Java 11+** - Linguagem principal do projeto
- **AWS SDK for Java 2.x** - Kit de desenvolvimento para integração com AWS
- **Jackson** - Biblioteca para processamento JSON
- **Maven** - Gerenciamento de dependências

### Serviços AWS
- **AWS Step Functions** - Orquestração de workflows
- **AWS IAM** - Gerenciamento de identidade e acesso
- **Amazon States Language (ASL)** - Definição de máquinas de estado

## 📁 Estrutura do Projeto

```
aws-step-functions-workflow/
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com/dio/stepfunctions/
│   │           ├── StepFunctionsWorkflowManager.java
│   │           ├── model/
│   │           │   ├── PedidoRequest.java
│   │           │   └── PedidoResponse.java
│   │           └── utils/
│   │               └── WorkflowUtils.java
│   └── test/
│       └── java/
│           └── com/dio/stepfunctions/
│               └── StepFunctionsWorkflowManagerTest.java
├── images/
│   ├── workflow-diagram.png
│   ├── step-functions-console.png
│   └── execution-result.png
├── docs/
│   ├── setup-guide.md
│   └── workflow-definition.json
├── pom.xml
├── README.md
└── .gitignore
```

## 🚦 Funcionalidades Implementadas

### 🔄 Workflow de Processamento de Pedidos
- **Recebimento de pedido** com validação de dados
- **Processamento automático** através de atividades Step Functions  
- **Tomada de decisão** baseada no status do processamento
- **Múltiplos caminhos de execução** (Aprovado/Rejeitado/Falha)
- **Limpeza automática de recursos** após execução

### 📊 Recursos Técnicos
- **Criação dinâmica** de atividades Step Functions
- **Configuração automática** de roles IAM necessárias
- **Máquina de estados** definida em Amazon States Language
- **Simulação de worker** para processamento de tarefas
- **Monitoramento** de execução com retry automático

## ⚙️ Como Configurar o Ambiente

### Pré-requisitos
- **Java 11 ou superior**
- **Maven 3.6+**
- **Conta AWS** com credenciais configuradas
- **AWS CLI** instalado e configurado

### 1. Configurar Credenciais AWS

```bash
# Via AWS CLI
aws configure

# Ou via variáveis de ambiente
export AWS_ACCESS_KEY_ID=sua_access_key
export AWS_SECRET_ACCESS_KEY=sua_secret_key
export AWS_DEFAULT_REGION=us-east-1
```

### 2. Clonar o Repositório

```bash
git clone https://github.com/seu-usuario/aws-step-functions-workflow.git
cd aws-step-functions-workflow
```

### 3. Compilar o Projeto

```bash
# Instalar dependências
mvn clean install

# Compilar sem executar testes
mvn clean compile
```

## 🚀 Como Executar

### Execução via Maven
```bash
mvn exec:java -Dexec.mainClass="com.dio.stepfunctions.StepFunctionsWorkflowManager"
```

### Execução via JAR
```bash
# Gerar JAR executável
mvn clean package

# Executar
java -jar target/aws-step-functions-workflow-1.0.0.jar
```

## 📖 Fluxo de Execução

```mermaid
graph TD
    A[Início] --> B[Criar Atividade]
    B --> C[Criar Role IAM]
    C --> D[Criar Máquina de Estados]
    D --> E[Executar Workflow]
    E --> F[Processar Pedido]
    F --> G{Status}
    G -->|Aprovado| H[Pedido Aprovado]
    G -->|Rejeitado| I[Pedido Rejeitado]
    G -->|Erro| J[Processamento Falhou]
    H --> K[Limpeza de Recursos]
    I --> K
    J --> K
    K --> L[Fim]
```

## 💡 Conceitos Aprendidos

### AWS Step Functions
- **Máquinas de Estado**: Definição de workflows usando Amazon States Language
- **Atividades**: Implementação de tarefas customizadas com workers externos
- **Estados de Escolha**: Lógica condicional para ramificação de fluxos
- **Tratamento de Erros**: Gestão de falhas e retry automático

### Java SDK 2.x
- **Clientes de Serviço**: Configuração de SfnClient e IamClient
- **Builders Pattern**: Construção de requests com fluent interface
- **Tratamento de Exceções**: Gestão adequada de SfnException e IamException
- **Processamento Assíncrono**: Implementação de polling para atividades

### Integração AWS
- **Políticas IAM**: Configuração de permissões para Step Functions
- **ARN Management**: Manipulação de Amazon Resource Names
- **Cross-Service Integration**: Comunicação entre Step Functions e IAM

## 🧪 Testes Realizados

### ✅ Testes de Funcionalidade
- **Criação de recursos AWS** - Verificação de ARNs válidos
- **Execução de workflow** - Validação de estados e transições  
- **Processamento de atividades** - Simulação de workers
- **Limpeza de recursos** - Remoção automática após execução

### ✅ Testes de Integração
- **Conectividade AWS** - Validação de credenciais e região
- **Permissões IAM** - Verificação de políticas necessárias
- **Estados de erro** - Comportamento em cenários de falha

## 📊 Capturas de Tela

### Console AWS Step Functions
![Console Step Functions](images/step-functions-console.png)
*Máquina de estado criada no console AWS mostrando o fluxo visual do workflow*

### Resultado da Execução
![Resultado Execução](images/execution-result.png)
*Log de execução demonstrando o processamento completo do pedido*

## 📚 Recursos de Estudo

### Documentação Oficial
- [AWS Step Functions](https://docs.aws.amazon.com/pt_br/step-functions/) - Guia completo do serviço
- [AWS SDK for Java 2.x](https://docs.aws.amazon.com/pt_br/sdk-for-java/latest/developer-guide/) - Documentação do SDK
- [Amazon States Language](https://states-language.net/spec.html) - Especificação da linguagem ASL

### Materiais Complementares
- [Exemplos AWS Step Functions](https://github.com/aws-samples/aws-stepfunctions-examples) - Repositório oficial de exemplos
- [Workshop Step Functions](https://catalog.us-east-1.prod.workshops.aws/workshops/6b2f0b0c-4d8c-4071-a51c-e6b3d3a9e8de) - Tutorial hands-on da AWS

## 🔧 Possíveis Melhorias

### Funcionalidades Futuras
- [ ] **Integração com Lambda** - Substituir atividades por funções Lambda
- [ ] **DynamoDB Integration** - Persistência de dados do workflow  
- [ ] **SNS Notifications** - Notificações de status via email/SMS
- [ ] **CloudWatch Logs** - Logging avançado e métricas customizadas
- [ ] **Terraform IaC** - Infraestrutura como código para provisionamento

### Otimizações Técnicas
- [ ] **Connection Pooling** - Reutilização de conexões AWS SDK
- [ ] **Retry Logic** - Implementação de backoff exponencial
- [ ] **Error Handling** - Tratamento mais granular de exceções
- [ ] **Unit Tests** - Cobertura completa de testes automatizados

## 🤝 Como Contribuir

1. **Fork** este repositório
2. **Crie** uma branch para sua feature (`git checkout -b feature/nova-funcionalidade`)
3. **Commit** suas mudanças (`git commit -am 'Adiciona nova funcionalidade'`)
4. **Push** para a branch (`git push origin feature/nova-funcionalidade`)
5. **Abra** um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👩‍💻 Autor

**Maria Eduarda de Souza**  

- GitHub: [@eududamais99](https://github.com/eududamais99)  
- LinkedIn: [Maria Eduarda](https://www.linkedin.com/in/maria-eduarda-de-souza-9540b6143/)  
- DIO: [dudam48](https://web.dio.me/users/dudam48?tab=achievements))

---

### 🎯 Entrega do Desafio

Este projeto foi desenvolvido como parte do **Desafio de Projeto** da [Digital Innovation One (DIO)](https://dio.me), demonstrando a implementação prática de workflows automatizados com **AWS Step Functions** usando **Java**. 

**Repositório:** [aws-step-functions-workflow](https://github.com/seu-usuario/aws-step-functions-workflow)  
**Descrição:** Implementação completa de workflow automatizado para processamento de pedidos usando AWS Step Functions, desenvolvido em Java com documentação técnica detalhada e exemplos práticos de uso.

---

⭐ **Se este projeto te ajudou, deixe uma estrela!** ⭐