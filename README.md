# 📦 ServeRest – API Testing Collection (Postman)

Este projeto contém uma collection do **Postman** criada para testar a API pública **ServeRest**  
🔗 https://serverest.dev

O foco está em **testes automatizados de API**, validação de contrato, regras de negócio e performance, demonstrando minhas habilidades como **QA Engineer**.

---

## 🎯 Objetivo

Aplicar testes automatizados em uma API REST para validar:

- Estrutura dos dados (JSON)
- Tipos de dados (string, number, array)
- Regras de negócio
- Status Code corretos
- Mensagens de retorno
- Performance da API
- Autenticação via Token
- Uso de variáveis e ambientes

---

## 🌐 Base URL

A API base é configurada no Environment do Postman:

```json
{
  "key": "baseUrl",
  "value": "https://serverest.dev"
}
```
## 🔐 Autenticação

Após o login, o token é automaticamente armazenado em uma variável de ambiente:
```
{{userToken}}
```

Ele é usado nos endpoints protegidos, como:

- Criar produto
- Editar usuário
- Deletar usuário

Script utilizado:

```
pm.environment.set("userToken", responseBody.authorization);

```

---

## 📁 Estrutura da Collection
```
ServeRest/
├── Login
│   └── Realizar login
│
├── Usuarios
│   ├── Listar usuários cadastrados
│   ├── Cadastrar usuário
│   ├── Buscar usuário por ID
│   ├── Editar usuário
│   └── Deletar usuário
│
├── Produtos
│   ├── Listar produtos cadastrados
│   ├── Cadastrar produto
│   ├── Buscar produto por ID
│   ├── Editar produto
│   └── Deletar produto
│
└── Carrinhos
    ├── Listar carrinhos cadastrados
    ├── Cadastrar carrinho
    ├── Buscar produto por ID Copy
    ├── Excluir carrinho e retornar produtos ao estoque
    └── Excluir carrinho
```

--- 

## ⚙️ Variáveis utilizadas
## Environment

| Variável        | Descrição             |
| --------------- | --------------------- |
| `{{baseUrl}}`   | URL base da API       |
| `{{userToken}}` | Token de autenticação |


## Globais

| Variável         | Descrição                         |
| ---------------- | --------------------------------- |
| `{{nome}}`       | Nome aleatório                    |
| `{{email}}`      | Email aleatório                   |
| `{{senha}}`      | Senha gerada                      |
| `{{id}}`         | ID do usuário criado              |
| `{{idProduto}}`  | ID do produto criado              |
| `{{descricao}}`  | Descrição aleatória               |
| `{{preco}}`      | Preço gerado automaticamente      |
| `{{quantidade}}` | Quantidade gerada automaticamente |

---

## ✅ Testes automatizados implementados

Todos os endpoints possuem testes automatizados para:

✅ Status Code

✅ Estrutura do corpo (body)

✅ Tipos de dados

✅ Validação de mensagens

✅ Content-type

✅ Performance

✅ Validação de listas com forEach

✅ Validação condicional por cenário

---

## 🚀 Como executar a collection

1. Abra o Postman

2. Clique em Import

3. Importe os arquivos:

   - ServeRest.postman_collection.json

   - ServeRest.postman_environment.json

4. Selecione o ambiente: ServeRest

--- 

## 💻 Tecnologias utilizadas

- Postman

- JavaScript

- API REST

- JSON

---

## 🧠 Competências demonstradas

- Testes de API

- Automação com Postman

- Validação de contrato

- Testes baseados em status code

- Manipulação de variáveis

- Geração dinâmica de dados

- Estruturação de cenários de teste

- Boas práticas de QA
