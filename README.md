# Laboratório AWS Serverless — S3, SNS, SQS e Lambda

Projeto de aprendizado prático sobre **arquitetura serverless orientada a eventos** na AWS. O laboratório demonstra como desacoplar componentes usando **Amazon S3**, **Amazon SNS**, **Amazon SQS** e **AWS Lambda** para processar imagens automaticamente em múltiplos formatos.

> Este repositório documenta minha prática de estudo. Foi escrito com minhas próprias palavras e não reproduz conteúdo protegido do material original do laboratório.

## Objetivos

- Entender o valor do desacoplamento de recursos.
- Comparar o uso de funções Lambda com instâncias EC2 para processamento orientado a eventos.
- Criar um tópico padrão do **Amazon SNS**.
- Criar e inscrever filas do **Amazon SQS** no tópico.
- Configurar notificações de evento no **Amazon S3**.
- Criar funções **AWS Lambda** a partir de pacotes de implantação existentes.
- Disparar Lambdas por mensagens SQS e validar o processamento.
- Monitorar execuções no **Amazon CloudWatch Logs**.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **Event-driven architecture** | Fluxo disparado por upload no S3 |
| **Fan-out** | Um evento S3 → SNS → múltiplas filas SQS |
| **Decoupling** | Produtor e consumidores desacoplados por filas |
| **Serverless compute** | Lambda processa imagens sem gerenciar servidores |
| **S3 event notification** | Filtro por prefixo `ingest/` e sufixo `.jpg` |
| **Observabilidade** | Validação por CloudWatch Logs e objetos gerados no S3 |

## Cenário

Ao fazer upload de uma imagem `.jpg` na pasta `ingest/` de um bucket S3, uma notificação de evento publica uma mensagem em um tópico SNS. O tópico faz *fan-out* para três filas SQS. Cada fila dispara uma função Lambda diferente, que gera uma versão da imagem:

- **thumbnail-queue** → `CreateThumbnail` → pasta `thumbnail/`
- **web-queue** → `CreateWebImage` → pasta `web/`
- **mobile-queue** → `CreateMobileImage` → pasta `mobile/`

## Arquitetura

![Arquitetura do laboratório serverless S3, SNS, SQS e Lambda](images/arquitetura-serverless.svg)

Diagrama original criado para este repositório a partir da descrição do laboratório.

## Pré-requisitos

- Ambiente de laboratório AWS com permissões para S3, SNS, SQS, Lambda e CloudWatch.
- Acesso ao Console de Gerenciamento da AWS.
- Arquivos de imagem `.jpg` para teste.
- Conhecimento básico de eventos, filas e funções serverless.

## Passo a passo (resumo da prática)

### 1) Criar o tópico SNS

1. Abrir **Simple Notification Service** → **Tópicos** → **Criar tópico**.
2. Selecionar tipo **Padrão**.
3. Definir um nome como `resize-image-topic-<numero>`.
4. Copiar o **ARN do tópico** e o **ID da conta (owner)** — serão usados na política e nas inscrições.

### 2) Criar as filas SQS e inscrevê-las

1. Abrir **Simple Queue Service** → **Criar fila**.
2. Criar três filas **Padrão**:
   - `thumbnail-queue`
   - `web-queue`
   - `mobile-queue`
3. Em cada fila, abrir **Assinaturas de SNS** → **Inscrever-se no tópico do Amazon SNS**.
4. Selecionar o tópico `resize-image-topic-*` (ou informar o ARN).

Com isso, uma única mensagem publicada no SNS é entregue às três filas (fan-out).

### 3) Configurar a notificação de evento do S3

1. No **SNS**, editar a **política de acesso** do tópico para permitir que o S3 publique mensagens:
   - manter permissões padrão do owner
   - adicionar statement permitindo `s3.amazonaws.com` executar `SNS:Publish`
   - restringir por `AWS:SourceAccount`
2. No **S3**, abrir o bucket do laboratório e ir em **Propriedades** → **Notificações de evento**.
3. Criar a notificação:
   - **Nome:** `resize-image-event`
   - **Prefixo:** `ingest/`
   - **Sufixo:** `.jpg`
   - **Tipo de evento:** Todos os eventos de criação de objetos
   - **Destino:** tópico SNS `resize-image-topic-*`

### 4) Criar e configurar as funções Lambda

Para cada função (Python 3.11, role de execução do laboratório):

| Função | Gatilho SQS | Handler | Saída |
|---|---|---|---|
| `CreateThumbnail` | `thumbnail-queue` | `CreateThumbnail.handler` | `thumbnail/Thumbnail-*` |
| `CreateWebImage` | `web-queue` | `CreateWebImage.handler` | `web/WebImage-*` |
| `CreateMobileImage` | `mobile-queue` | `CreateMobileImage.handler` | `mobile/MobileImage-*` |

Passos por função:
1. **Criar função** do zero, selecionando a execution role existente.
2. **Adicionar gatilho** SQS com **batch size = 1**.
3. Fazer upload do pacote `.zip` com o código.
4. Ajustar o **Handler** e a descrição.
5. Salvar.

### 5) Testar o fluxo

1. Baixar uma imagem `.jpg` de teste (ex.: `AWS.jpg`, `HappyFace.jpg`, `MonaLisa.jpg`).
2. No bucket S3, entrar na pasta `ingest/`.
3. Fazer upload do arquivo `.jpg`.
4. Aguardar o processamento.

### 6) Validar o resultado

1. Em **Lambda** → função → **Monitorar** → **Visualizar logs do CloudWatch**, confirmar invocações e mensagens `REPORT`.
2. No bucket S3, verificar as pastas criadas:
   - `thumbnail/`
   - `web/`
   - `mobile/`
3. Confirmar que cada pasta contém a imagem redimensionada correspondente.

## Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| Upload em `ingest/*.jpg` | Notificação enviada ao SNS |
| Fan-out SNS → SQS | Mensagem entregue às 3 filas |
| Gatilhos Lambda | Cada fila dispara sua função |
| Saída no S3 | Imagens geradas em `thumbnail/`, `web/`, `mobile/` |
| CloudWatch Logs | Invocações, duração e eventuais erros visíveis |

## Boas práticas

- Desacoplar produtores e consumidores com SNS/SQS para aumentar resiliência.
- Usar **batch size** adequado e tratamento de erros/DLQ em produção.
- Restringir políticas (SNS/S3) ao mínimo necessário; evitar `Principal: *` fora do laboratório.
- Nomear prefixos/sufixos de evento para evitar disparos desnecessários.
- Monitorar métricas e logs no CloudWatch; configurar alarmes para falhas.
- Não publicar credenciais, ARNs sensíveis ou dados reais em repositórios.

## Limpeza / encerramento

- Remover objetos de teste do bucket, se aplicável.
- Encerrar o laboratório para excluir recursos provisionados.
- Não deixar filas, tópicos ou funções de teste em contas reais sem necessidade.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    └── arquitetura-serverless.svg
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

---

**Data da atividade:** 06 de outubro de 2026.
