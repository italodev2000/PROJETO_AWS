# Análise Comparativa Técnica e Econômica: Data Center Local vs. Nuvem AWS

> **Projeto AV2 – Cloud Solution Challenge**  
> **Tema:** Plataforma de Monitoramento IoT, Visualização Analítica e Alertas  
> **Documento Complementar de Arquitetura**

---

## 1. Objetivo da Análise

Este documento apresenta uma avaliação técnica, operacional e financeira comparando a hospedagem da plataforma de monitoramento IoT em uma infraestrutura tradicional local (*On-Premises*) frente à arquitetura serverless proposta na Amazon Web Services (AWS). O objetivo é fundamentar a tomada de decisão arquitetural considerando custos (CAPEX vs. OPEX), elasticidade, resiliência, segurança e agilidade de entrega.

---

## 2. Matriz Comparativa de Infraestrutura

A tabela a seguir confronta os dois modelos de implantação em dez dimensões críticas para sistemas de telemetria IoT em larga escala:

| Dimensão de Análise | Data Center Local (On-Premises) | Nuvem AWS (Arquitetura Proposta) | Vantagem Técnica |
| :--- | :--- | :--- | :---: |
| **1. Investimento Inicial** | **Alto CAPEX:** exige aquisição antecipada de servidores físicos, storages, switches, nobreaks, obra civil e sistema de refrigeração. | **Zero CAPEX:** modelo 100% OPEX sob demanda, sem necessidade de compra prévia de hardware ou licenças perpétuas. | **AWS** |
| **2. Custo Operacional** | **Fixo e elevado:** despesas contínuas com energia elétrica, climatização, links dedicados de internet e equipe de operação 24/7, independentemente do uso. | **Variável e proporcional:** pagamento estritamente conforme o volume de mensagens trafegadas (IoT Core), execuções (Lambda) e armazenamento (S3/DynamoDB). | **AWS** |
| **3. Escalabilidade** | **Rígida e lenta:** limitada à capacidade física instalada. Expandir de 1.000 para 10.000 sensores exige cotação, compra e instalação (semanas ou meses). | **Elástica e instantânea:** serviços gerenciados escalam horizontalmente de forma automática para suportar picos repentinos sem intervenção manual. | **AWS** |
| **4. Disponibilidade e Resiliência** | **Dependente de redundância local:** exige investimento duplicado em geradores, múltiplos provedores de internet e hardware redundante para evitar ponto único de falha. | **Alta disponibilidade nativa:** serviços como DynamoDB, S3, IoT Core e Lambda operam distribuídos automaticamente em múltiplas Zonas de Disponibilidade (Multi-AZ). | **AWS** |
| **5. Segurança Física** | **Responsabilidade integral da empresa:** exige controle biométrico de acesso, CFTV, vigilância patrimonial e supressão de incêndio. | **Gerenciada pela AWS:** data centers auditados sob rigorosas certificações globais (ISO 27001, SOC 1/2/3, PCI-DSS). | **AWS** |
| **6. Segurança Lógica** | **Configuração manual:** exige administração dedicada de firewalls de borda, VPNs, segmentação VLAN e controle de acesso interno. | **Modelo Compartilhado + Automação:** controle granular via AWS IAM (*Least Privilege*), certificados X.509 no IoT Core, criptografia nativa (KMS) e isolamento via VPC Endpoints. | **AWS** |
| **7. Backup e Disaster Recovery (DR)** | **Complexo e oneroso:** depende de fitas magnéticas, rotinas manuais ou manutenção de um segundo site físico distante para recuperação de desastres. | **Automatizado e durável:** Amazon S3 oferece durabilidade de 99,999999999% (11 noves) com replicação automática entre zonas e opção de replicação entre regiões (*Cross-Region*). | **AWS** |
| **8. Manutenção e Operação** | **Alta sobrecarga operacional:** equipe precisa realizar troca de discos, atualização de firmware, patches de sistema operacional e tuning de bancos de dados. | **Abstração de infraestrutura (Serverless):** a AWS gerencia hardware, SO e runtime; a equipe concentra 100% do esforço nas regras de negócio e análise de dados. | **AWS** |
| **9. Velocidade de Provisionamento (Time-to-Market)** | **Lento (dias a meses):** bloqueado por processos de compras, entrega logística e montagem física de racks. | **Imediato (segundos a minutos):** ambientes completos podem ser provisionados rapidamente via console ou Infraestrutura como Código (IaC). | **AWS** |
| **10. Previsibilidade Financeira** | **Previsível, porém ineficiente:** custo mensal fixo facilita o orçamento anual, mas gera desperdício financeiro nos períodos de ociosidade dos sensores. | **Requer governança FinOps:** exige monitoramento de consumo e alarmes no AWS Budgets para evitar custos inesperados em caso de dispositivos enviando dados em loop. | **Local** *(apenas para carga constante)* |

---

## 3. Síntese dos Pilares Avaliados

### 3.1 Custos (CAPEX vs. OPEX)
Em um cenário de monitoramento IoT com 1.000 dispositivos enviando 1 mensagem por minuto, o custo estimado na AWS é de aproximadamente **US$ 39,00/mês**. Em um data center local, apenas o custo de energia elétrica, climatização, link redundante e amortização de um único servidor físico superaria em dezenas de vezes esse valor mensal, tornando o modelo *on-premises* financeiramente inviável para projetos com crescimento gradual.

### 3.2 Escalabilidade e Elasticidade
Cargas de IoT são naturalmente variáveis: novos lotes de sensores são ativados em ondas e incidentes operacionais geram rajadas simultâneas de alertas. Enquanto o data center local obriga o superdimensionamento prévio (pagando por capacidade ociosa para suportar o pico), a arquitetura serverless da AWS absorve picos de requisições sob demanda e reduz recursos automaticamente quando o tráfego diminui.

### 3.3 Disponibilidade
Alcançar um SLA de 99,9% ou superior em infraestrutura própria requer duplicação de links de fibra óptica, geradores a diesel, nobreaks redundantes e clusters de servidores. Na arquitetura AWS proposta, a tolerância a falhas de hardware e queda de energia já está embutida nativamente na arquitetura Multi-AZ dos serviços gerenciados.

### 3.4 Segurança
No modelo local, falhas de configuração em firewalls ou atrasos na aplicação de patches de segurança expõem a rede corporativa. Na AWS, a adoção de sub-redes privadas (Amazon VPC), Gateway VPC Endpoints (que mantêm o tráfego entre Lambda, DynamoDB e S3 fora da internet pública) e autenticação mútua via certificados X.509 eleva o nível de proteção com menor esforço operacional.

---

## 4. Análise Crítica: Quando o Data Center Local ou Híbrido Faz Sentido?

Embora a nuvem AWS seja amplamente superior para a plataforma proposta, uma decisão arquitetural madura deve reconhecer cenários de exceção em que o processamento local permanece indispensável:

* **Latência Sub-milissegundo (Tempo Real Crítico):** Em linhas industriais pesadas onde sensores operam em altíssima frequência (ex.: 100 Hz a 1 kHz) para acionar paradas de emergência de máquinas em menos de 1 milissegundo, o tempo de ida e volta até a nuvem (*round-trip time*) é inaceitável.
* **Conectividade Intermitente ou Isolamento Geográfico:** Operações em minas subterrâneas, plataformas marítimas ou áreas rurais sem cobertura estável de internet não podem depender exclusivamente da nuvem para tomada de decisão imediata.

> **Solução Recomendada para Cenários Críticos (Arquitetura Híbrida / Edge Computing):**  
> Nesses casos específicos, recomenda-se evoluir a arquitetura para um modelo híbrido utilizando o **AWS IoT Greengrass** instalado em gateways locais na fábrica (*Edge*). Dessa forma, o processamento crítico de segurança ocorre localmente sem depender da internet, enquanto os dados consolidados e séries históricas continuam sendo sincronizados com a nuvem AWS para dashboards gerenciais e análise preditiva.
