# StepFunctionsWorkflowManager.java - Classe Principal

```java
package com.dio.stepfunctions;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.node.ObjectNode;
import software.amazon.awssdk.core.exception.SdkException;
import software.amazon.awssdk.regions.Region;
import software.amazon.awssdk.services.iam.IamClient;
import software.amazon.awssdk.services.iam.model.*;
import software.amazon.awssdk.services.sfn.SfnClient;
import software.amazon.awssdk.services.sfn.model.*;

import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStream;
import java.util.List;
import java.util.Scanner;

/**
 * Classe principal para demonstração de AWS Step Functions com Java
 * Implementa um workflow automatizado que integra diferentes componentes
 * 
 * @author Seu Nome
 * @version 1.0
 */
public class StepFunctionsWorkflowManager {
    
    private static final String DASHES = "------------------------------------------------------------";
    private static final Region REGION = Region.US_EAST_1;
    
    private final SfnClient sfnClient;
    private final IamClient iamClient;
    private final ObjectMapper objectMapper;
    
    public StepFunctionsWorkflowManager() {
        this.sfnClient = SfnClient.builder().region(REGION).build();
        this.iamClient = IamClient.builder().region(REGION).build();
        this.objectMapper = new ObjectMapper();
    }
    
    public static void main(String[] args) {
        StepFunctionsWorkflowManager manager = new StepFunctionsWorkflowManager();
        manager.executarWorkflowDemo();
    }
    
    /**
     * Método principal que executa a demonstração do workflow
     */
    public void executarWorkflowDemo() {
        System.out.println("🚀 Iniciando demonstração de AWS Step Functions com Java");
        System.out.println(DASHES);
        
        String activityName = "ProcessarPedidoDIO";
        String stateMachineName = "WorkflowProcessamentoPedidos";
        String roleName = "StepFunctionsExecutionRole";
        
        try {
            // Etapa 1: Criar uma atividade
            System.out.println("📋 Etapa 1: Criando atividade...");
            String activityArn = criarAtividade(activityName);
            System.out.println("✅ Atividade criada com ARN: " + activityArn);
            System.out.println(DASHES);
            
            // Etapa 2: Criar role IAM
            System.out.println("🔐 Etapa 2: Criando role IAM...");
            String roleArn = criarIAMRole(roleName);
            System.out.println("✅ Role criada com ARN: " + roleArn);
            System.out.println(DASHES);
            
            // Etapa 3: Criar máquina de estados
            System.out.println("⚙️ Etapa 3: Criando máquina de estados...");
            String stateDefinition = criarDefinicaoEstado(activityArn);
            String stateMachineArn = criarMaquinaEstados(roleArn, stateMachineName, stateDefinition);
            System.out.println("✅ Máquina de estados criada com ARN: " + stateMachineArn);
            System.out.println(DASHES);
            
            // Etapa 4: Executar a máquina de estados
            System.out.println("▶️ Etapa 4: Executando workflow...");
            String executionArn = executarWorkflow(stateMachineArn, "{ \"pedidoId\": \"12345\", \"valor\": 99.99 }");
            System.out.println("✅ Execução iniciada com ARN: " + executionArn);
            
            // Simular processamento da atividade
            simularProcessamentoAtividade(activityArn);
            
            // Aguardar conclusão e verificar status
            aguardarConclusao(executionArn);
            
            // Etapa 5: Limpeza de recursos
            System.out.println("🧹 Etapa 5: Limpando recursos...");
            limparRecursos(activityArn, stateMachineArn, roleName);
            System.out.println("✅ Recursos limpos com sucesso!");
            
        } catch (Exception e) {
            System.err.println("❌ Erro durante execução: " + e.getMessage());
            e.printStackTrace();
        }
        
        System.out.println(DASHES);
        System.out.println("🎉 Demonstração concluída com sucesso!");
    }
    
    /**
     * Cria uma atividade no Step Functions
     */
    public String criarAtividade(String activityName) {
        try {
            CreateActivityRequest request = CreateActivityRequest.builder()
                .name(activityName)
                .build();
                
            CreateActivityResponse response = sfnClient.createActivity(request);
            return response.activityArn();
            
        } catch (SfnException e) {
            System.err.println("Erro ao criar atividade: " + e.awsErrorDetails().errorMessage());
            throw new RuntimeException(e);
        }
    }
    
    /**
     * Cria role IAM para execução do Step Functions
     */
    public String criarIAMRole(String roleName) {
        String assumeRolePolicy = "{\n" +
            "  \"Version\": \"2012-10-17\",\n" +
            "  \"Statement\": [\n" +
            "    {\n" +
            "      \"Effect\": \"Allow\",\n" +
            "      \"Principal\": {\n" +
            "        \"Service\": \"states.amazonaws.com\"\n" +
            "      },\n" +
            "      \"Action\": \"sts:AssumeRole\"\n" +
            "    }\n" +
            "  ]\n" +
            "}";
        
        try {
            CreateRoleRequest request = CreateRoleRequest.builder()
                .roleName(roleName)
                .assumeRolePolicyDocument(assumeRolePolicy)
                .description("Role para execução de Step Functions - Desafio DIO")
                .build();
                
            CreateRoleResponse response = iamClient.createRole(request);
            
            // Anexar política básica para Step Functions
            anexarPoliticaRole(roleName);
            
            return response.role().arn();
            
        } catch (IamException e) {
            System.err.println("Erro ao criar role IAM: " + e.awsErrorDetails().errorMessage());
            throw new RuntimeException(e);
        }
    }
    
    /**
     * Anexa política necessária à role
     */
    private void anexarPoliticaRole(String roleName) {
        try {
            AttachRolePolicyRequest request = AttachRolePolicyRequest.builder()
                .roleName(roleName)
                .policyArn("arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole")
                .build();
                
            iamClient.attachRolePolicy(request);
            
        } catch (IamException e) {
            System.err.println("Erro ao anexar política: " + e.awsErrorDetails().errorMessage());
        }
    }
    
    /**
     * Cria a definição do estado em formato Amazon States Language (JSON)
     */
    public String criarDefinicaoEstado(String activityArn) {
        String stateDefinition = "{\n" +
            "  \"Comment\": \"Workflow de processamento de pedidos - Desafio DIO\",\n" +
            "  \"StartAt\": \"ProcessarPedido\",\n" +
            "  \"States\": {\n" +
            "    \"ProcessarPedido\": {\n" +
            "      \"Type\": \"Task\",\n" +
            "      \"Resource\": \"" + activityArn + "\",\n" +
            "      \"Next\": \"ValidarResultado\"\n" +
            "    },\n" +
            "    \"ValidarResultado\": {\n" +
            "      \"Type\": \"Choice\",\n" +
            "      \"Choices\": [\n" +
            "        {\n" +
            "          \"Variable\": \"$.status\",\n" +
            "          \"StringEquals\": \"aprovado\",\n" +
            "          \"Next\": \"PedidoAprovado\"\n" +
            "        },\n" +
            "        {\n" +
            "          \"Variable\": \"$.status\",\n" +
            "          \"StringEquals\": \"rejeitado\",\n" +
            "          \"Next\": \"PedidoRejeitado\"\n" +
            "        }\n" +
            "      ],\n" +
            "      \"Default\": \"ProcessamentoFalhou\"\n" +
            "    },\n" +
            "    \"PedidoAprovado\": {\n" +
            "      \"Type\": \"Pass\",\n" +
            "      \"Result\": \"Pedido processado e aprovado com sucesso!\",\n" +
            "      \"End\": true\n" +
            "    },\n" +
            "    \"PedidoRejeitado\": {\n" +
            "      \"Type\": \"Pass\",\n" +
            "      \"Result\": \"Pedido foi rejeitado pelo sistema\",\n" +
            "      \"End\": true\n" +
            "    },\n" +
            "    \"ProcessamentoFalhou\": {\n" +
            "      \"Type\": \"Fail\",\n" +
            "      \"Cause\": \"Falha no processamento do pedido\"\n" +
            "    }\n" +
            "  }\n" +
            "}";
        
        return stateDefinition;
    }
    
    /**
     * Cria a máquina de estados
     */
    public String criarMaquinaEstados(String roleArn, String stateMachineName, String definition) {
        try {
            CreateStateMachineRequest request = CreateStateMachineRequest.builder()
                .definition(definition)
                .name(stateMachineName)
                .roleArn(roleArn)
                .type(StateMachineType.STANDARD)
                .build();
                
            CreateStateMachineResponse response = sfnClient.createStateMachine(request);
            return response.stateMachineArn();
            
        } catch (SfnException e) {
            System.err.println("Erro ao criar máquina de estados: " + e.awsErrorDetails().errorMessage());
            throw new RuntimeException(e);
        }
    }
    
    /**
     * Executa o workflow
     */
    public String executarWorkflow(String stateMachineArn, String input) {
        try {
            StartExecutionRequest request = StartExecutionRequest.builder()
                .stateMachineArn(stateMachineArn)
                .input(input)
                .name("execucao-demo-" + System.currentTimeMillis())
                .build();
                
            StartExecutionResponse response = sfnClient.startExecution(request);
            return response.executionArn();
            
        } catch (SfnException e) {
            System.err.println("Erro ao executar workflow: " + e.awsErrorDetails().errorMessage());
            throw new RuntimeException(e);
        }
    }
    
    /**
     * Simula o processamento da atividade
     */
    private void simularProcessamentoAtividade(String activityArn) {
        try {
            System.out.println("🔄 Simulando processamento da atividade...");
            
            // Buscar por tarefas da atividade
            GetActivityTaskRequest taskRequest = GetActivityTaskRequest.builder()
                .activityArn(activityArn)
                .workerName("worker-demo-dio")
                .build();
            
            GetActivityTaskResponse taskResponse = sfnClient.getActivityTask(taskRequest);
            
            if (taskResponse.taskToken() != null && !taskResponse.taskToken().isEmpty()) {
                System.out.println("📨 Tarefa recebida, processando...");
                
                // Simular processamento e retornar sucesso
                String resultado = "{ \"status\": \"aprovado\", \"mensagem\": \"Pedido processado com sucesso!\", \"timestamp\": " + System.currentTimeMillis() + " }";
                
                SendTaskSuccessRequest successRequest = SendTaskSuccessRequest.builder()
                    .taskToken(taskResponse.taskToken())
                    .output(resultado)
                    .build();
                
                sfnClient.sendTaskSuccess(successRequest);
                System.out.println("✅ Tarefa processada com sucesso!");
            }
            
        } catch (Exception e) {
            System.err.println("Erro no processamento da atividade: " + e.getMessage());
        }
    }
    
    /**
     * Aguarda a conclusão da execução
     */
    private void aguardarConclusao(String executionArn) {
        try {
            boolean concluida = false;
            int tentativas = 0;
            int maxTentativas = 10;
            
            while (!concluida && tentativas < maxTentativas) {
                DescribeExecutionRequest request = DescribeExecutionRequest.builder()
                    .executionArn(executionArn)
                    .build();
                    
                DescribeExecutionResponse response = sfnClient.describeExecution(request);
                String status = response.statusAsString();
                
                System.out.println("📊 Status da execução: " + status);
                
                if ("SUCCEEDED".equals(status)) {
                    System.out.println("🎯 Execução concluída com sucesso!");
                    System.out.println("📄 Resultado: " + response.output());
                    concluida = true;
                } else if ("FAILED".equals(status) || "ABORTED".equals(status)) {
                    System.out.println("❌ Execução falhou: " + response.error());
                    concluida = true;
                } else {
                    Thread.sleep(2000); // Aguarda 2 segundos
                }
                
                tentativas++;
            }
            
        } catch (Exception e) {
            System.err.println("Erro ao verificar status: " + e.getMessage());
        }
    }
    
    /**
     * Remove recursos criados durante a demonstração
     */
    private void limparRecursos(String activityArn, String stateMachineArn, String roleName) {
        try {
            // Deletar máquina de estados
            DeleteStateMachineRequest deleteStateMachine = DeleteStateMachineRequest.builder()
                .stateMachineArn(stateMachineArn)
                .build();
            sfnClient.deleteStateMachine(deleteStateMachine);
            
            // Deletar atividade
            DeleteActivityRequest deleteActivity = DeleteActivityRequest.builder()
                .activityArn(activityArn)
                .build();
            sfnClient.deleteActivity(deleteActivity);
            
            // Deletar role IAM
            DetachRolePolicyRequest detachPolicy = DetachRolePolicyRequest.builder()
                .roleName(roleName)
                .policyArn("arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole")
                .build();
            iamClient.detachRolePolicy(detachPolicy);
            
            DeleteRoleRequest deleteRole = DeleteRoleRequest.builder()
                .roleName(roleName)
                .build();
            iamClient.deleteRole(deleteRole);
            
        } catch (Exception e) {
            System.err.println("Erro na limpeza de recursos: " + e.getMessage());
        }
    }
}
```