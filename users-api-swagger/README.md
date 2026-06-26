# 📝 Users API Swagger UI

Este projeto fornece um **Swagger UI** para visualizar o arquivo `swagger.yaml` da Users API.

O projeto segue a abordagem **API-First**, em que a **definição da API vem antes da implementação**.  
A equipe primeiro escreve e valida a especificação (endpoints, parâmetros, respostas, autenticação) e só depois implementa a lógica do backend.

O Swagger UI permite:

- Visualizar e explorar a API de forma interativa.
- Testar chamadas e respostas diretamente no navegador.
- Validar a especificação antes de escrever código, garantindo consistência na implementação.

Dessa forma, a documentação se torna **o contrato oficial da API**, servindo como referência para toda a equipe e facilitando integração entre sistemas.

---

## 🛠 Tecnologias usadas

- OpenAPI 3.0
- Swagger UI
- Docker

---

## 📂 Estrutura do projeto

```text
users-api-swagger
│
├── src
│   └── swagger.yaml
│
├── Dockerfile
└── README.md
```

- `src/swagger.yaml` → Arquivo de definição da API (OpenAPI 3.0).
- `Dockerfile` → Define o container com Swagger UI apontando para o `swagger.yaml`.
- `README.md` → Este guia de instruções.

---

## ⚙️ Pré-requisitos

- [Docker](https://www.docker.com/) instalado na sua máquina.
- Navegador web para acessar o Swagger UI.

---

## 🏗 Instruções para build

No terminal, dentro da pasta do projeto:

```bash
docker build -t users-api-swagger .
```

Isso vai criar a imagem Docker com o Swagger UI configurado para usar o swagger.yaml local.

---

## ▶️ Instruções para rodar

Rode o container:
```bash
docker run -p 8080:80 users-api-swagger
```

- Porta 8080 no seu computador é mapeada para a porta 80 do container.
- Abra o navegador em http://localhost:8080 para acessar o Swagger UI com o seu swagger.yaml.

---

## 💡 Observações

- O Swagger UI abre direto o `swagger.yaml` local.
- Alterações feitas no `swagger.yaml` requerem rebuild da imagem para refletir no container.