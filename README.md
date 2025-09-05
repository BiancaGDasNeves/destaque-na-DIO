Desafio 1

Diretório do BootCamp Santander Code Girls - 2025 

### ![AWS Sticker](https://img.icons8.com/color/96/amazon-web-services.png) AWS – Fundamentos da Nuvem  

Este repositório contém o material do **Desafio 1**, voltado para introduzir os conceitos fundamentais da computação em nuvem utilizando os principais serviços da **Amazon Web Services (AWS)**.  

O objetivo é falarmos um pouco sobre o que foi abordado até o momento, aprendemos um pouco dos conceitos de nuvem, tais como o uso de serviços essenciais como **Amazon EC2, Amazon EBS e Amazon S3**.  


![AWS Logo](https://media.giphy.com/media/QBd2kLB5qDmysEXre9/giphy.gif)  
### 1. Introdução à AWS  
A **Amazon Web Services (AWS)** é a plataforma de computação em nuvem da Amazon, que oferece uma ampla gama de serviços sob demanda, como computação, armazenamento e banco de dados, com pagamento baseado no uso.  
  <img width="870" height="748" alt="image" src="https://github.com/user-attachments/assets/1cf5f886-ab99-4287-9b39-43af54f7bca2" />

- Benefícios: escalabilidade, elasticidade, alta disponibilidade e segurança.  
- Estrutura global: composta por **Regiões** (localizações físicas) e **Zonas de Disponibilidade** (datacenters independentes dentro de cada região).
  <img width="872" height="535" alt="image" src="https://github.com/user-attachments/assets/9108e142-9bb2-4501-8051-7f6474ec8518" />

---

![Cloud](https://media.giphy.com/media/coxQHKASG60HrHtvkt/giphy.gif)  
### 2. Fundamentos da AWS  
Nesta seção o destaque ficou para:  

- **Modelo de responsabilidade compartilhada**: define o que é responsabilidade da AWS e o que é responsabilidade do cliente.  
- **Modelo de cobrança**: o uso dos recursos segue a abordagem *pay-as-you-go* (pague conforme o uso).  
- **IAM (Identity and Access Management)**: gerenciamento de usuários, grupos, permissões e credenciais de acesso.  
- **Rede e segurança**: noções iniciais sobre VPC (Virtual Private Cloud) e grupos de segurança.  


---

### ![EC2](https://media.giphy.com/media/26AHONQ79FdWZhAI0/giphy.gif)  
### 3. Amazon EC2 (Elastic Compute Cloud)  
Foi aprersentado o **Amazon EC2** como um serviço de máquinas virtuais escaláveis. Permitindo executar aplicações sem a necessidade de manter infraestrutura física.  

- Criação e gerenciamento de instâncias.  
- Tipos de instâncias para diferentes cenários de uso.  
- Ciclo de vida da instância (inicialização, parada e encerramento).  
- Conexão via SSH e configuração de segurança por meio de Security Groups e chaves de acesso (Key Pairs).  
**Neste ponto fiz um post do nosso forum fazendo uma analogia engraçada**
  <img width="862" height="612" alt="image" src="https://github.com/user-attachments/assets/84e73a78-a10d-41c3-aad9-ba5e6179d61d" />

---

### ![EBS](https://media.giphy.com/media/j5h5WnKbb6q7fKcMdw/giphy.gif)  
### 4. Amazon EBS (Elastic Block Store)  
O **Amazon EBS** fornece volumes de armazenamento persistentes que podem ser anexados às instâncias EC2.  

- Diferente do armazenamento local, o EBS persiste mesmo após a instância ser desligada.  
- Tipos de volumes: SSDs otimizados para desempenho e HDDs para throughput.  
- Possibilidade de aumentar a capacidade de um volume conforme a necessidade.  
- Recursos de **Snapshots** para backup e recuperação.  
**Mais uma publicação**
  <img width="883" height="689" alt="image" src="https://github.com/user-attachments/assets/b4a822ab-2fa9-4450-a8c4-a1c9998112fa" />

---

### ![S3](https://media.giphy.com/media/LmNwrBhejkK9EFP504/giphy.gif) 
### 5. Amazon S3 (Simple Storage Service)  
O **Amazon S3** é um serviço de armazenamento de objetos altamente escalável, seguro e durável.  

- Estrutura baseada em **buckets** (recipientes de dados) e **objetos** (arquivos).  
- Classes de armazenamento para diferentes custos e necessidades (Standard, Infrequent Access, Glacier).  
- Configuração de permissões e políticas de acesso.  
- Funcionalidades adicionais: versionamento, replicação e integração com outros serviços AWS.  

