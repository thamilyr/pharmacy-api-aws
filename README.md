# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 04/05/2026
**Empresa:** Abstergo Industries
**Responsável:** Thamily Gimenes Rissi

---

## 📌 Introdução

Este relatório apresenta o processo de implementação de serviços em nuvem utilizando a AWS, com o objetivo de otimizar custos, melhorar a escalabilidade e aumentar a eficiência operacional da empresa Abstergo Industries.

O projeto foi desenvolvido com foco na criação de uma plataforma virtual de farmácia, simulando um ambiente real de aplicação.

---

## 🎯 Descrição do Projeto

O projeto foi dividido em três etapas principais, cada uma utilizando um serviço da AWS com foco em redução de custos e melhoria de desempenho:

---

### 🔹 Etapa 1: Amazon EC2

* **Nome da ferramenta:** Amazon EC2
* **Foco da ferramenta:** Hospedagem da aplicação backend
* **Descrição do caso de uso:**
  O Amazon EC2 foi utilizado para hospedar a API desenvolvida em Java com Spring Boot. Essa abordagem permite controle total da infraestrutura, com possibilidade de ajustar recursos conforme a demanda, evitando custos desnecessários com servidores ociosos.

---

### 🔹 Etapa 2: Amazon RDS

* **Nome da ferramenta:** Amazon RDS (PostgreSQL)
* **Foco da ferramenta:** Gerenciamento de banco de dados
* **Descrição do caso de uso:**
  O Amazon RDS foi utilizado para armazenar os dados da aplicação, como produtos e pedidos da farmácia. Com ele, não é necessário gerenciar manualmente backups, atualizações ou segurança do banco, reduzindo custos operacionais e tempo de manutenção.

---

### 🔹 Etapa 3: Amazon S3

* **Nome da ferramenta:** Amazon S3
* **Foco da ferramenta:** Armazenamento de arquivos
* **Descrição do caso de uso:**
  O Amazon S3 foi utilizado para armazenar imagens dos produtos da farmácia. Ele oferece alta durabilidade e baixo custo, sendo ideal para armazenar arquivos estáticos sem sobrecarregar o servidor principal.

---

## ✅ Conclusão

A implementação dos serviços AWS proporcionou uma infraestrutura escalável, segura e com melhor custo-benefício para a aplicação.

Os principais benefícios observados foram:

* Redução de custos com infraestrutura física
* Escalabilidade sob demanda
* Maior segurança e disponibilidade dos dados
* Facilidade de manutenção

Recomenda-se a continuidade do uso desses serviços e a evolução da arquitetura com novas soluções, como autenticação com AWS Cognito e automação de deploy (CI/CD).

---

## 📎 Anexos

* Link do repositório no GitHub
* Documentação da API (Swagger)
* Scripts de banco de dados
* Prints da aplicação em execução

---

**Assinatura do Responsável pelo Projeto:**
Thamily Gimenes Rissi
