# 🎫 API de Gestão de Chamados com Spring Boot, Swagger e PostgreSQL

Este projeto é uma **API REST para gestão de chamados (Help Desk)**, desenvolvida em **Java** utilizando **Spring Boot**, com persistência em **PostgreSQL** e documentação interativa através do **Swagger / OpenAPI**.

O objetivo do projeto é demonstrar, de forma prática, como construir uma API backend **bem estruturada**, aplicando **boas práticas de arquitetura**, regras de negócio bem definidas e **Arquitetura Hexagonal (Ports & Adapters)**.

---

## 🚀 Funcionalidades

- Criação de chamados de suporte
- Listagem de chamados
- Busca de chamado por ID
- Atualização de status do chamado
- Encerramento de chamados
- Regras de negócio centralizadas no domínio
- Documentação interativa com Swagger/OpenAPI

---

## 🧠 Regras de Negócio

- Todo chamado é criado com status **ABERTO**
- Chamados **ENCERRADOS** não podem ser alterados
- A data de criação é definida automaticamente
- A data de encerramento é registrada ao finalizar o chamado

---

## 🛠️ Tecnologias Utilizadas

- **Java 21**
- **Spring Boot 3**
- **Spring Web**
- **Spring Data JPA**
- **PostgreSQL**
- **Swagger / OpenAPI (SpringDoc)**
- **Bean Validation**
- **Maven**
- **JUnit 5**

---

## 🧠 Conceitos Aplicados

- Arquitetura Hexagonal (Ports & Adapters)
- Separação de responsabilidades
- Domínio rico e desacoplado de frameworks
- Uso de interfaces para entrada e saída (Ports)
- Boas práticas em APIs REST
- Injeção de dependências
- Organização de código voltada para manutenção e evolução

---

## 📌 Endpoints Disponíveis

### Criar Chamado
**POST** `/api/chamados`

### Listar Chamados
**GET** `/api/chamados`

### Buscar Chamado por ID
**GET** `/api/chamados/{id}`

### Atualizar Status do Chamado
**PUT** `/api/chamados/{id}/status`

### Encerrar Chamado
**PUT** `/api/chamados/{id}/encerrar`

---

## 🧪 Documentação com Swagger

Após iniciar a aplicação, acesse:
http://localhost:8080/swagger-ui.html ou http://localhost:8080/swagger-ui/index.html

---

## ▶️ Como executar o projeto

### Pré-requisitos

- Java 21
- Maven
- PostgreSQL

### Passos

1. Clone o repositório
```bash
git clone https://github.com/seu-usuario/helpdesk-api.git

Configure o banco de dados no arquivo application.properties

Execute a aplicação

mvn spring-boot:run
