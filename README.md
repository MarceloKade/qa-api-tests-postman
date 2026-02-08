# API QA Testing Project (Postman)

Projeto de testes de API utilizando **Postman** para validar endpoints REST públicos.

Este projeto demonstra:

- Testes positivos
- Testes negativos
- Validações de status code
- Validação de tempo de resposta
- Validação de JSON
- Organização de collections
- Uso de environments
- Evidências de execução (screenshots)

---

# Tecnologias utilizadas

- Postman
- API pública JSONPlaceholder
- Test scripts em JavaScript (Postman)

---

# Estrutura do projeto

```
qa-api-tests-postman/
│
│
├── collections/
│ └── users-api.postman_collection.json
│
├── environments/
│ └── qa.postman_environment.json
│
├── screenshots/
│ ├── collection-runner-positive.png
│ ├── collection-runner-negative.png
│ ├── get-users.png
│ ├── create-user.png
│ └── user-not-found.png
└── README.md
```

---

# Cobertura de testes

## Testes Positivos

- ✔️ Listar usuários
- ✔️ Buscar usuário específico
- ✔️ Criar usuário
- ✔️ Atualizar usuário

---

## 🔹 Testes Negativos

- ❌ Usuário inexistente
- ❌ POST com body inválido

---

# Environment

O environment foi configurado para:

- Base URL da API
- Facilitar troca de ambientes
- Melhor organização dos testes

base_url = https://jsonplaceholder.typicode.com

Exemplo:

{{base_url}}/users

---

# Evidências de execução

## Collection Runner (Testes positivos)

Execução completa da coleção validando fluxos positivos.

![Runner Positive](./screenshots/collection-runner-positive.png)

---

## Collection Runner (Testes negativos)

Execução validando cenários de erro e respostas inesperadas.

![Runner Negative](./screenshots/collection-runner-negative.png)

---

## Criar usuário

Validação de criação com retorno de ID.

![Create User](./screenshots/create-user-body.png)

---

# Objetivo do projeto

Demonstrar conhecimentos básicos de:

- Testes de API
- Postman
- Estruturação de testes
- Validações automatizadas
- Boas práticas de QA

---

# Autor

**Marcelo Cardoso Kade**

---
