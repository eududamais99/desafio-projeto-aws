# Classes Auxiliares para o Projeto

## PedidoRequest.java
```java
package com.dio.stepfunctions.model;

import com.fasterxml.jackson.annotation.JsonProperty;

/**
 * Classe que representa a requisição de um pedido
 * 
 * @author Seu Nome
 * @version 1.0
 */
public class PedidoRequest {
    
    @JsonProperty("pedidoId")
    private String pedidoId;
    
    @JsonProperty("valor")
    private double valor;
    
    @JsonProperty("clienteId")
    private String clienteId;
    
    @JsonProperty("descricao")
    private String descricao;
    
    // Construtor padrão
    public PedidoRequest() {}
    
    // Construtor com parâmetros
    public PedidoRequest(String pedidoId, double valor, String clienteId, String descricao) {
        this.pedidoId = pedidoId;
        this.valor = valor;
        this.clienteId = clienteId;
        this.descricao = descricao;
    }
    
    // Getters e Setters
    public String getPedidoId() {
        return pedidoId;
    }
    
    public void setPedidoId(String pedidoId) {
        this.pedidoId = pedidoId;
    }
    
    public double getValor() {
        return valor;
    }
    
    public void setValor(double valor) {
        this.valor = valor;
    }
    
    public String getClienteId() {
        return clienteId;
    }
    
    public void setClienteId(String clienteId) {
        this.clienteId = clienteId;
    }
    
    public String getDescricao() {
        return descricao;
    }
    
    public void setDescricao(String descricao) {
        this.descricao = descricao;
    }
    
    @Override
    public String toString() {
        return String.format("PedidoRequest{pedidoId='%s', valor=%.2f, clienteId='%s', descricao='%s'}", 
                           pedidoId, valor, clienteId, descricao);
    }
}
```

## PedidoResponse.java
```java
package com.dio.stepfunctions.model;

import com.fasterxml.jackson.annotation.JsonProperty;

/**
 * Classe que representa a resposta do processamento de um pedido
 * 
 * @author Seu Nome
 * @version 1.0
 */
public class PedidoResponse {
    
    @JsonProperty("status")
    private String status;
    
    @JsonProperty("mensagem")
    private String mensagem;
    
    @JsonProperty("timestamp")
    private long timestamp;
    
    @JsonProperty("pedidoId")
    private String pedidoId;
    
    // Construtor padrão
    public PedidoResponse() {}
    
    // Construtor com parâmetros
    public PedidoResponse(String status, String mensagem, String pedidoId) {
        this.status = status;
        this.mensagem = mensagem;
        this.pedidoId = pedidoId;
        this.timestamp = System.currentTimeMillis();
    }
    
    // Getters e Setters
    public String getStatus() {
        return status;
    }
    
    public void setStatus(String status) {
        this.status = status;
    }
    
    public String getMensagem() {
        return mensagem;
    }
    
    public void setMensagem(String mensagem) {
        this.mensagem = mensagem;
    }
    
    public long getTimestamp() {
        return timestamp;
    }
    
    public void setTimestamp(long timestamp) {
        this.timestamp = timestamp;
    }
    
    public String getPedidoId() {
        return pedidoId;
    }
    
    public void setPedidoId(String pedidoId) {
        this.pedidoId = pedidoId;
    }
    
    @Override
    public String toString() {
        return String.format("PedidoResponse{status='%s', mensagem='%s', pedidoId='%s', timestamp=%d}", 
                           status, mensagem, pedidoId, timestamp);
    }
}
```

## WorkflowUtils.java
```java
package com.dio.stepfunctions.utils;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.dio.stepfunctions.model.PedidoRequest;
import com.dio.stepfunctions.model.PedidoResponse;

import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

/**
 * Classe utilitária para operações comuns do workflow
 * 
 * @author Seu Nome
 * @version 1.0
 */
public class WorkflowUtils {
    
    private static final ObjectMapper objectMapper = new ObjectMapper();
    private static final DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm:ss");
    
    /**
     * Converte objeto para JSON string
     */
    public static String toJson(Object objeto) {
        try {
            return objectMapper.writeValueAsString(objeto);
        } catch (JsonProcessingException e) {
            throw new RuntimeException("Erro ao converter para JSON: " + e.getMessage(), e);
        }
    }
    
    /**
     * Converte JSON string para objeto
     */
    public static <T> T fromJson(String json, Class<T> classe) {
        try {
            return objectMapper.readValue(json, classe);
        } catch (JsonProcessingException e) {
            throw new RuntimeException("Erro ao converter de JSON: " + e.getMessage(), e);
        }
    }
    
    /**
     * Gera ID único para pedido
     */
    public static String gerarPedidoId() {
        return "PED-" + System.currentTimeMillis();
    }
    
    /**
     * Formata timestamp para data legível
     */
    public static String formatarTimestamp(long timestamp) {
        LocalDateTime dateTime = LocalDateTime.ofEpochSecond(timestamp / 1000, 0, java.time.ZoneOffset.UTC);
        return dateTime.format(formatter);
    }
    
    /**
     * Valida se um pedido é válido para processamento
     */
    public static boolean validarPedido(PedidoRequest pedido) {
        return pedido != null 
               && pedido.getPedidoId() != null 
               && !pedido.getPedidoId().trim().isEmpty()
               && pedido.getValor() > 0;
    }
    
    /**
     * Simula lógica de aprovação de pedido
     */
    public static PedidoResponse processarPedido(PedidoRequest pedido) {
        if (!validarPedido(pedido)) {
            return new PedidoResponse("rejeitado", "Dados do pedido inválidos", pedido.getPedidoId());
        }
        
        // Simular aprovação baseada no valor
        if (pedido.getValor() <= 1000.00) {
            return new PedidoResponse("aprovado", 
                                    "Pedido aprovado automaticamente - valor baixo", 
                                    pedido.getPedidoId());
        } else if (pedido.getValor() <= 5000.00) {
            return new PedidoResponse("aprovado", 
                                    "Pedido aprovado após análise - valor médio", 
                                    pedido.getPedidoId());
        } else {
            return new PedidoResponse("rejeitado", 
                                    "Pedido rejeitado - valor muito alto para aprovação automática", 
                                    pedido.getPedidoId());
        }
    }
    
    /**
     * Exibe banner de início da aplicação
     */
    public static void exibirBanner() {
        System.out.println("╔══════════════════════════════════════════════════════════════╗");
        System.out.println("║                    AWS Step Functions                       ║");
        System.out.println("║              Workflow Automatizado - DIO                    ║");
        System.out.println("║                                                              ║");
        System.out.println("║  🚀 Processamento de Pedidos com Java                       ║");
        System.out.println("╚══════════════════════════════════════════════════════════════╝");
        System.out.println();
    }
    
    /**
     * Exibe estatísticas finais
     */
    public static void exibirEstatisticas(long tempoInicio, int totalPedidos, int aprovados, int rejeitados) {
        long tempoTotal = System.currentTimeMillis() - tempoInicio;
        
        System.out.println("\n" + "=".repeat(60));
        System.out.println("📊 ESTATÍSTICAS DA EXECUÇÃO");
        System.out.println("=".repeat(60));
        System.out.printf("⏱️  Tempo total de execução: %d ms%n", tempoTotal);
        System.out.printf("📦 Total de pedidos processados: %d%n", totalPedidos);
        System.out.printf("✅ Pedidos aprovados: %d%n", aprovados);
        System.out.printf("❌ Pedidos rejeitados: %d%n", rejeitados);
        System.out.printf("📈 Taxa de aprovação: %.1f%%%n", 
                         totalPedidos > 0 ? (aprovados * 100.0 / totalPedidos) : 0);
        System.out.println("=".repeat(60));
    }
}
```

## .gitignore
```
# Compiled class file
*.class

# Log file
*.log

# BlueJ files
*.ctxt

# Mobile Tools for Java (J2ME)
.mtj.tmp/

# Package Files #
*.jar
*.war
*.nar
*.ear
*.zip
*.tar.gz
*.rar

# Virtual machine crash logs
hs_err_pid*
replay_pid*

# Maven
target/
pom.xml.tag
pom.xml.releaseBackup
pom.xml.versionsBackup
pom.xml.next
release.properties
dependency-reduced-pom.xml
buildNumber.properties
.mvn/timing.properties
.mvn/wrapper/maven-wrapper.jar

# IDE
.idea/
*.iws
*.iml
*.ipr
.vscode/
*.swp
*.swo

# OS
.DS_Store
.DS_Store?
._*
.Spotlight-V100
.Trashes
ehthumbs.db
Thumbs.db

# AWS
*.pem
.aws/
```

## workflow-definition.json
```json
{
  "Comment": "Workflow de processamento de pedidos - Desafio DIO",
  "StartAt": "ProcessarPedido",
  "States": {
    "ProcessarPedido": {
      "Type": "Task",
      "Resource": "${ActivityArn}",
      "Retry": [
        {
          "ErrorEquals": ["States.ALL"],
          "IntervalSeconds": 2,
          "MaxAttempts": 3,
          "BackoffRate": 2.0
        }
      ],
      "Catch": [
        {
          "ErrorEquals": ["States.ALL"],
          "Next": "ProcessamentoFalhou"
        }
      ],
      "Next": "ValidarResultado"
    },
    "ValidarResultado": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.status",
          "StringEquals": "aprovado",
          "Next": "PedidoAprovado"
        },
        {
          "Variable": "$.status", 
          "StringEquals": "rejeitado",
          "Next": "PedidoRejeitado"
        }
      ],
      "Default": "ProcessamentoFalhou"
    },
    "PedidoAprovado": {
      "Type": "Pass",
      "Result": {
        "resultado": "sucesso",
        "mensagem": "Pedido processado e aprovado com sucesso!"
      },
      "End": true
    },
    "PedidoRejeitado": {
      "Type": "Pass", 
      "Result": {
        "resultado": "rejeitado",
        "mensagem": "Pedido foi rejeitado pelo sistema"
      },
      "End": true
    },
    "ProcessamentoFalhou": {
      "Type": "Fail",
      "Cause": "Falha no processamento do pedido",
      "Error": "ProcessingError"
    }
  }
}
```