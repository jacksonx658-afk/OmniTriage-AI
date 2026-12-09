# OmniTriage AI

API REST desenvolvida em Java e Spring Boot para triagem e suporte automatizado. O sistema consulta uma base de conhecimento interna (RAG) para responder dúvidas e classifica cada chamado antes de salvá-lo no banco de dados.

## O que faz

* Responde dúvidas cruzando a pergunta do usuário com documentos da base de conhecimento.
* Classifica o tipo e a prioridade do atendimento com base no contexto da mensagem.
* Armazena o histórico das interações e os dados dos chamados em banco relacional.

## Tecnologias

* Java 17+
* Spring Boot (Web, Data JPA)
* Integração direta via API REST com modelo de linguagem (LLM)
* Banco de Dados Relacional
* Maven

## Configuração e Execução

1. Clone o repositório:
```bash
git clone https://github.com
cd OmniTriage-AI
```

2. Defina as variáveis de ambiente ou ajuste o `application.properties` com os dados do banco e a chave da API do modelo:
```properties
DB_URL=jdbc:postgresql://localhost:5432/omnitriage
DB_USER=usuario
DB_PASSWORD=senha
LLM_API_KEY=sua_chave
```

3. Rode o projeto:
```bash
./mvnw spring-boot:run
```

*(No Windows, use `mvnw.cmd spring-boot:run`)*

