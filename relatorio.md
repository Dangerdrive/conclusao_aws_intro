# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 01/08/2025
**Empresa:** Abstergo Industries  
**Responsável:** Felippe de Alencar  

---

## Introdução  
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Felippe de Alencar. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.  

---

## Descrição do Projeto  
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:  

### Etapa 1: **Amazon EC2 Auto Scaling**  
- **Foco da ferramenta:** Otimização de custos com servidores  
- **Caso de uso:**  
  Substitui servidores físicos subutilizados por instâncias EC2 escaláveis. Durante picos de demanda (ex: entregas mensais), o sistema automaticamente adiciona capacidade computacional, e reduz durante períodos de baixa atividade.  
- **Principal ganho:** Redução de até 70% nos custos com infraestrutura física e ociosidade.  

### Etapa 2: **AWS Lambda (Serverless)**  
- **Foco da ferramenta:** Automação de processos  
- **Caso de uso:**  
  Executa funções sem servidor para tarefas repetitivas como: processamento de pedidos, integração com sistemas de parceiros (via API), e geração de relatórios de estoque. Cobrado apenas pelo tempo de execução.  
- **Principal ganho:** Eliminação de custos com servidores dedicados para tarefas pontuais (economia de ~90% comparado a soluções tradicionais).  

### Etapa 3: **Amazon S3 Intelligent-Tiering**  
- **Foco da ferramenta:** Armazenamento de dados custo-eficiente  
- **Caso de uso:**  
  Armazena documentos fiscais, registros de transações e manuais de produtos. Move automaticamente dados pouco acessados para tiers de baixo custo, sem penalidade de recuperação.  
- **Principal ganho:** Redução de até 40% nos custos de armazenamento em comparação a soluções on-premise.  

---

## Conclusão  
A implementação dessas ferramentas na Abstergo Industries trará:  
1. Redução imediata de custos com infraestrutura.  
2. Escalabilidade automática para demandas sazonais.  
3. Eliminação de gastos desnecessários com ociosidade de recursos.  

Recomenda-se ainda explorar serviços como **AWS Cost Explorer** para monitoramento contínuo de custos.  

---

## Referências  
- [Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)  
- [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)  
- [Amazon S3 Intelligent-Tiering](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering.html)  
- [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/cost-explorer-what-is.html)  

**Assinatura do Responsável pelo Projeto:**  
Felippe de Alencar


**Descrição da tarefa:**
É um desafio de projeto, como se estivessemos entrando em uma empresa farmaceutica que não tem nada de cloud instalado. Esta empresa tem o objetivo de ser uma empresa que revende para outras empresas e farmácias que revendem para o cliente final. Então a empresa é basicamente um hub de distribuição de medicamentos e se comunica com várias outras empresas. O gestor chega e pergunta: "Não entendo nada de cloud, o que vocês podem fazer para me ajudar a reduzir custos?". Então temos que pensar em 3 ferramentas que podemos implementar para reduzir custos e precisamos falar com o principal ganho com o uso de cada ferramenta.