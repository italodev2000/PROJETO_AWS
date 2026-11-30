# Projeto AV2 – Cloud Solution Challenge
## Monitoramento IoT na AWS: Plataforma de Sensores, Visualização e Alertas

* **Disciplina:** Computação em Nuvem
* **Tema:** Monitoramento IoT
* **Equipe:** 6 integrantes
* **Data de Apresentação:** 07/12/2026

---

## 1. Descrição do Problema

### 1.1 Contextualização
Em ambientes industriais, agrícolas ou de infraestrutura crítica, sensores distribuídos coletam continuamente dados como temperatura, umidade, pressão e consumo energético. Sem uma plataforma centralizada, esses dados permanecem isolados, impossibilitando:
* Visualização em tempo real do estado dos equipamentos;
* Detecção precoce de anomalias (ex.: superaquecimento, falha de sensor);
* Emissão automatizada de alertas para equipes de manutenção;
* Análise histórica para manutenção preditiva.

### 1.2 Problema Central
Como projetar uma arquitetura em nuvem capaz de ingerir, armazenar, processar e visualizar dados de milhares de sensores IoT, emitindo alertas em tempo real, com escalabilidade, segurança e custo controlado?

### 1.3 Requisitos Funcionais

| Requisito | Descrição |
| :--- | :--- |
| **RF01** | Conexão segura de dispositivos via MQTT |
| **RF02** | Ingestão contínua de telemetria (temperatura, umidade, pressão, status) |
| **RF03** | Armazenamento de dados históricos para consultas e análises |
| **RF04** | Dashboard com visualização em tempo real e histórica |
| **RF05** | Emissão de alertas automáticos quando limiares são violados |
| **RF06** | Monitoramento da saúde operacional da plataforma |

### 1.4 Requisitos Não-Funcionais

| Requisito | Descrição |
| :--- | :--- |
| **RNF01** | Escalabilidade horizontal para suportar 10.000+ dispositivos |
| **RNF02** | Latência de ingestão < 2 segundos |
| **RNF03** | Disponibilidade mínima de 99,9% |
| **RNF04** | Segurança baseada em menor privilégio (IAM) |
| **RNF05** | Custo otimizado para carga variável |

---

## 2. Solução Proposta: Visão Geral

A arquitetura proposta utiliza serviços gerenciados da AWS para construir uma plataforma IoT serverless e escalável. O fluxo de dados segue o padrão: **Ingestão → Processamento → Armazenamento → Visualização/Alerta**.

![Diagrama de Arquitetura AWS](UML/diagrama_aws_av2.png)

### 2.1 Fluxo de Dados Detalhado
1. **Coleta:** Sensores publicam telemetria no AWS IoT Core via MQTT sobre TLS (porta 8883).
2. **Roteamento:** IoT Rules Engine avalia cada mensagem e encaminha para:
   * **Lambda** (processamento em tempo real e verificação de limiares);
   * **S3** (persistência de dados brutos para análises futuras).
3. **Processamento:** Lambda verifica se os valores violam limites configurados (ex.: temperatura > 80°C). Se sim, publica em tópico SNS.
4. **Armazenamento:** DynamoDB mantém o estado atual dos dispositivos, metadados e histórico de alertas. S3 armazena séries temporais brutas.
5. **Visualização:** Grafana consulta DynamoDB (dados recentes) e Athena/S3 (histórico) para dashboards.
6. **Alerta:** SNS entrega notificações aos responsáveis via e-mail/SMS.
7. **Observabilidade:** CloudWatch coleta logs de Lambda, métricas de IoT Core e dispara alarmes operacionais.

---

## 3. Serviços AWS Utilizados e Justificativas Técnicas

### 3.1 Serviços Principais (Mínimo 6 exigidos)

| # | Serviço | Categoria | Função na Arquitetura | Justificativa Técnica |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **AWS IoT Core** | Computação/Ingestão | Broker MQTT gerenciado para conexão segura de dispositivos e roteamento de mensagens | Elimina a necessidade de gerenciar servidores MQTT; suporta milhões de dispositivos simultâneos; integra-se nativamente com Rules Engine para roteamento sem código |
| **2** | **AWS Lambda** | Computação | Processamento serverless de eventos para detecção de anomalias e acionamento de alertas | Modelo pay-per-execution ideal para cargas intermitentes de IoT; escala automaticamente com o volume de mensagens; sem custo em períodos ociosos |
| **3** | **Amazon S3** | Armazenamento | Data lake para dados brutos de telemetria e armazenamento de longo prazo | Durabilidade de 99,999999999%; custo extremamente baixo para armazenamento infrequente; integra-se com Athena para consultas SQL sobre dados históricos |
| **4** | **Amazon DynamoDB** | Banco de Dados | Armazenamento de metadados de dispositivos, estado atual e registro de alertas | NoSQL serverless com latência de milissegundos de dígito único; escala horizontalmente sem gestão de servidores; ideal para padrões de acesso por chave (`deviceId`) |
| **5** | **Amazon VPC** | Redes | Isolamento de rede para recursos computacionais (Lambda em subnets privadas, endpoints VPC) | Permite segmentação de rede e comunicação privada entre serviços sem exposição à internet pública; requisito de segurança para ambientes corporativos |
| **6** | **AWS IAM** | Segurança | Controle de acesso baseado em menor privilégio para todos os serviços e dispositivos | Garante que cada componente acesse apenas os recursos necessários; políticas granulares para IoT Core, Lambda, DynamoDB e S3 |
| **7** | **Amazon CloudWatch** | Monitoramento | Coleta de logs, métricas operacionais e alarmes de saúde da plataforma | Visibilidade centralizada sobre execuções Lambda, mensagens IoT e erros; alarmes proativos para equipe de operações |

### 3.2 Serviços Complementares

| Serviço | Função | Justificativa |
| :--- | :--- | :--- |
| **Amazon SNS** | Notificações de alerta | Pub/Sub totalmente gerenciado; entrega para e-mail, SMS, push e webhooks; integração nativa com Lambda |
| **Amazon Managed Grafana** | Dashboard em tempo real | Visualização sem gerenciamento de servidores; conecta-se diretamente a DynamoDB e Athena; suporta alertas visuais |
| **Amazon Athena** | Consultas SQL sobre S3 | Análise serverless de dados históricos sem carregar em banco; pay-per-query |
| **AWS IoT Device Shadow** | Estado dos dispositivos | Mantém a última leitura conhecida mesmo com dispositivo offline; essencial para dashboards de status |

### 3.3 Justificativa da Escolha do Banco de Dados: DynamoDB vs. RDS

| Critério | DynamoDB | RDS | Decisão |
| :--- | :--- | :--- | :--- |
| **Padrão de acesso** | Chave-valor (`deviceId + timestamp`) | Consultas complexas com JOINs | IoT usa acesso por chave |
| **Escalabilidade** | Horizontal automática, sem limite prático | Vertical com downtime; leitura via réplicas | Sensores crescem linearmente |
| **Modelo de custo** | Pay-per-request; zero em ociosidade | Cobrança por instância/hora mesmo ocioso | Carga imprevisível de IoT |
| **Operação** | Totalmente gerenciado, serverless | Requer dimensionamento e patches | Equipe focada em arquitetura, não em DBA |
| **Latência** | Milissegundos de dígito único | Depende da instância e carga | Consistente em qualquer escala |

> **Exceção:** RDS seria justificado se houvesse necessidade de relatórios relacionais complexos com múltiplos JOINs em tempo real, o que não é o caso central desta plataforma.

---

## 4. Comparativo Técnico: Data Center Local vs. AWS

O comparativo detalhado está disponível em **[docs/comparativo-datacenter.md](docs/ComparativoTécnico-DataCenterLocalvs.NuvemAWS.md)**.

| Critério | Data Center Local | AWS Cloud | Vantagem |
| :--- | :--- | :--- | :---: |
| **Investimento Inicial** | Alto CAPEX: servidores, licenças, obra física, refrigeração | Zero ou mínimo; OPEX sob demanda | **AWS** |
| **Custo Operacional** | Fixo e contínuo (energia, refrigeração, manutenção) | Variável conforme uso real | **AWS** (cargas variáveis) |
| **Escalabilidade** | Limitada ao hardware adquirido; semanas/meses para expandir | Instantânea e virtualmente ilimitada | **AWS** |
| **Disponibilidade** | Dependente de redundância física local | Alta disponibilidade nativa via Multi-AZ | **AWS** |
| **Segurança Física** | Responsabilidade total da empresa | Gerenciada pela AWS sob padrões globais | **AWS** |
| **Segurança Lógica** | Gerenciada manualmente pela equipe local | Modelo de Responsabilidade Compartilhada + IAM | **AWS** (com config. adequada) |
| **Backup e DR** | Complexo; fitas ou site secundário | Automatizado via S3, AWS Backup, replicação | **AWS** |
| **Manutenção** | Reparos físicos, troca de discos, firmware | Focada em arquitetura e código | **AWS** |
| **Velocidade de Provisionamento** | Dias, semanas ou meses | Minutos ou segundos | **AWS** |
| **Previsibilidade de Custos** | Previsível, mas rígido | Requer FinOps contínuo; pode surpreender | **Local** (cargas constantes) |

---

## 5. Segurança da Arquitetura

### 5.1 Modelo de Responsabilidade Compartilhada

| Responsabilidade | AWS | Cliente |
| :--- | :---: | :---: |
| Segurança física dos data centers | ✅ | — |
| Hardware e virtualização | ✅ | — |
| Rede global | ✅ | — |
| Configuração de IAM | — | ✅ |
| Políticas de acesso a buckets S3 | — | ✅ |
| Criptografia de dados (em trânsito e repouso) | — | ✅ |
| Atualização de código Lambda | — | ✅ |
| Configuração de Security Groups | — | ✅ |

### 5.2 Práticas de Segurança Implementadas
* **IAM Least Privilege:** Cada função Lambda possui role específica com permissões mínimas (ex.: `dynamodb:PutItem` na tabela de alertas).
* **Criptografia em trânsito:** MQTT sobre TLS (porta 8883); HTTPS para APIs.
* **Criptografia em repouso:** S3 com SSE-S3; DynamoDB com criptografia gerenciada pela AWS.
* **VPC Endpoints:** Lambda acessa DynamoDB e S3 via endpoints privados, sem tráfego pela internet pública.
* **IoT Policies:** Cada dispositivo possui política restrita ao seu tópico MQTT (ex.: `sensors/device-001/telemetry`).

---

## 6. Estimativa de Custos (Cenário de Referência)

**Premissas:** 1.000 dispositivos ativos, 1 mensagem por minuto por dispositivo (1.440.000 mensagens/mês), payload de 5 KB e retenção de 30 dias em DynamoDB e 1 ano em S3.

| Serviço | Estimativa Mensal (USD) | Observação |
| :--- | :---: | :--- |
| **AWS IoT Core** | ~$15 | Conectividade + mensagens |
| **AWS Lambda** | ~$5 | 1,44M execuções; 128 MB; 200 ms |
| **Amazon DynamoDB** | ~$10 | On-demand; escritas e leituras |
| **Amazon S3** | ~$3 | 216 GB/mês acumulados |
| **Amazon SNS** | ~$1 | 1.000 alertas/mês |
| **CloudWatch** | ~$5 | Logs e métricas |
| **Total estimado** | **~$39/mês** | — |

## 7. Apresentação e Gestão (Trello , PDF)

*📋 **Quadro Trello da Equipe:** 

**[![Quadro Trello da Equipe](Trello/Trello.png)](https://trello.com/b/R1IncCxo/projetotccaws)**

* 📊 **Apresentação de Slides:** 

**[![Visualizar Slides da Apresentação (PDF)](Apresentacao/Projeto%20AV2%20%E2%80%94%20Cloud%20Solution%20Challenge.pdf)**




