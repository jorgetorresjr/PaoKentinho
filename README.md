# 🥖 Pão Kentinho - Backend

API REST desenvolvida em **Java** com **Spring Boot** para gerenciamento de pães e controle de fornadas em tempo real.

---

## 📌 Sobre o Projeto

O **Pão Kentinho** resolve um problema comum: clientes chegam à padaria sem saber se o pão está fresco ou quando sairá a próxima fornada.  
A aplicação permite cadastrar tipos de pão, registrar fornadas e calcular o tempo restante até o pão ficar pronto.

---

## 🎯 Objetivo

Fornecer uma API capaz de informar, em tempo real, o **status das fornadas de pão**, ajudando clientes a tomarem melhores decisões sobre quando comprar.

---

## 🧠 Regra de Negócio

Cada pão possui um **tempo de preparo** definido.  
Quando uma fornada é registrada, o sistema calcula se o pão já está pronto ou quanto tempo falta para ficar pronto. O resultado é retornado ao cliente via DTO.

### Lógica aplicada

- **agora < horario_saida** → pão em produção  
- **agora >= horario_saida** → pão pronto

### Cálculo do tempo restante

```java
Duration.between(agora, horarioSaida).toMinutes();
```

Essa lógica é processada no backend e retornada ao cliente através de um **FornadaDTO** que contém status e tempo restante.

---

## 🏗️ Arquitetura

O sistema segue arquitetura em camadas:

- **Controller**  
  Define os endpoints REST.

- **DTO**  
  `FornadaDTO` encapsula dados da fornada, status e tempo restante.

- **Repository**  
  `FacadeRepository` realiza acesso ao banco via JDBC.

- **Model**  
  Entidades do sistema: **Pao**, **Fornada**.

---

## 🚀 Tecnologias Utilizadas

- **Java 17+**  
- **Spring Boot**  
- **JDBC** (sem uso de ORM/JPA)  
- **MySQL**  
- **API REST**

---

## 📌 Funcionalidades

### 🥖 Pães
- **Cadastro** de tipos de pão.  
- **Definição** do tempo de forno por tipo.  
- **Listagem** e consulta por ID.

### 🔥 Fornadas
- **Registro** de nova fornada.  
- **Associação** com tipo de pão.  
- **Armazenamento** do horário de saída.  
- **Listagem** de fornadas.

### 👤 Cliente
- **Consulta** do status das fornadas.  
- Retorno com: **indicação se o pão está pronto** e **tempo restante em minutos**.

---

## 🌐 Endpoints

### Pães

| **Método** | **Endpoint** | **Descrição** |
|---|---|---|
| POST | /paes | Criar pão |
| GET | /paes | Listar pães |
| GET | /paes/{id} | Buscar por ID |

### Fornadas

| **Método** | **Endpoint** | **Descrição** |
|---|---|---|
| POST | /fornadas/{paoId} | Criar fornada |
| GET | /fornadas | Listar fornadas |

### Cliente Regra de Negócio

| **Método** | **Endpoint** | **Descrição** |
|---|---|---|
| GET | /cliente/status-fornadas | Status das fornadas |

---

## 🔄 Fluxo do Sistema

1. **Dono** cadastra os tipos de pão.  
2. **Padeiro** registra uma fornada associada a um tipo de pão.  
3. Sistema salva o **horário de saída** da fornada.  
4. **Cliente** consulta o status das fornadas.  
5. Backend calcula se o pão está pronto e quanto tempo falta.

---

## 🗄️ Banco de Dados

**Script SQL**

```sql
CREATE DATABASE paoKentinho;

USE paoKentinho;

CREATE TABLE pao (
    id INT AUTO_INCREMENT PRIMARY KEY,
    tipo VARCHAR(30) NOT NULL,
    descricao TEXT,
    tempo_forno INT NOT NULL
);

CREATE TABLE fornada (
    id INT AUTO_INCREMENT PRIMARY KEY,
    pao_id INT NOT NULL,
    horario_saida TIME NOT NULL,
    FOREIGN KEY (pao_id) REFERENCES pao(id)
);
```

---

## ▶️ Como executar o projeto

**Pré-requisitos**

- Java 17+  
- MySQL  
- Maven

**Passos**

```bash
git clone https://github.com/jorgetorresjr/PaoKentinho
cd PaoKentinho
./mvnw spring-boot:run
```

### Configuração do banco

Edite o arquivo `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/paoKentinho
spring.datasource.username=SEU_USUARIO
spring.datasource.password=SUA_SENHA
```

---

## 🔗 Frontend

Interface de visualização (simples):  
**[https://github.com/jorgetorresjr/PaoKentinhoFront](https://github.com/jorgetorresjr/PaoKentinhoFront)**

---

## 📚 Aprendizados

- Desenvolvimento de **APIs REST** com Spring Boot.  
- Uso de **JDBC** para controle direto do banco sem ORM.  
- Implementação de regras de negócio no backend.  
- Manipulação de tempo com **LocalTime** e `Duration`.  
- Uso de **DTO** para separar lógica de apresentação.

---

## ⚠️ Observações

- Projeto sem uso de ORM (JPA/Hibernate).  
- Foco principal no **backend**.  
- Frontend utilizado apenas para consumo da API.

---

## 📎 Autor

**Jorge Luís Torres**

- GitHub: [https://github.com/jorgetorresjr](https://github.com/jorgetorresjr)  
- LinkedIn: [https://linkedin.com/in/jorge-luís-t](https://linkedin.com/in/jorge-luís-t)

---
