# Authentication API

Uma API RESTful de autenticação construída com .NET 10, seguindo princípios de Clean Architecture e utilizando MongoDB como banco de dados.

[![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)
[![C#](https://img.shields.io/badge/C%23-14.0-239120?logo=csharp)](https://docs.microsoft.com/dotnet/csharp/)
[![MongoDB](https://img.shields.io/badge/MongoDB-6.0-47A248?logo=mongodb)](https://www.mongodb.com/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

---

## 🚀 Início Rápido

### Pré-requisitos
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [MongoDB](https://www.mongodb.com/try/download/community) (ou Docker)

### Instalação em 3 Passos

```sh
# 1. Clone o repositório
git clone https://github.com/CLJmellem/AuthenticationAPI.git
cd AuthenticationAPI

# 2. Configure o appsettings.json (veja seção de Configuração abaixo)
# Edite src/Auth.Api/appsettings.json com suas configurações

# 3. Execute a aplicação
cd src/Auth.Api
dotnet run
```

### MongoDB via Docker (Recomendado)

```sh
docker run -d -p 27017:27017 --name mongodb mongo:latest
```

### Acesse a Documentação Interativa

Após iniciar a aplicação, acesse:

```
https://localhost:7035/scalar/v1
```

---

## ⚙️ Configuração

Edite o arquivo `src/Auth.Api/appsettings.json` com suas configurações:

### MongoDB
```json
"MongoDbSettings": {
  "ConnectionString": "Your-Connection-String",             // Sua connection string
  "DatabaseName": "Your-DatabaseName"                       // Nome do banco de dados
}
```

### JWT (Autenticação)
```json
"Jwt": {
  "Key": "sua-chave-secreta-aqui-minimo-32-caracteres",     // Chave para assinar tokens
  "Issuer": "SeuIssuer",                                    // Emissor do token
  "Audience": "SeuAudience",                                // Audiência do token
  "Expiration": "30"                                        // Tempo de expiração em minutos
}
```

### Criptografia
```json
"Encryption": {
  "Key": "sua-chave-de-criptografia"  // Chave para criptografia adicional
}
```

**⚠️ Importante:** Nunca commite chaves reais no repositório. Use variáveis de ambiente ou Azure Key Vault em produção.

---

## 📋 Funcionalidades

### ✅ Implementado (v1)
- **Registro de usuários** - Validação robusta com FluentValidation
- **Login com JWT** - Autenticação segura com tokens JWT
- **Criptografia de senhas** - BCrypt para hash de senhas
- **Validação automática** - Pipeline com FluentValidation
- **Tratamento global de exceções** - Middleware personalizado
- **Documentação interativa** - Scalar/OpenAPI
- **Persistência em MongoDB** - Repository Pattern

### 🔄 Próximas Features
- Refresh Token
- Confirmação de email
- Recuperação de senha

---

## 📚 Exemplos de Uso

### Registrar Usuário
```http
POST /api/v1/authentication/register
Content-Type: application/json

{
  "username": "usuario",
  "email": "usuario@email.com",
  "password": "SenhaForte123!",
  "confirmPassword": "SenhaForte123!"
}
```

### Login
```http
POST /api/v1/authentication/login
Content-Type: application/json

{
  "email": "usuario@email.com",
  "password": "SenhaForte123!"
}
```

**Resposta:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiration": "2024-01-15T14:30:00Z"
}
```

---

## 🏗️ Arquitetura

O projeto segue **Clean Architecture** com 4 camadas:

```
┌─────────────────────────────────────┐
│   Auth.Api (Apresentação)           │
│   Controllers, Middleware           │
└───────────────┬─────────────────────┘
                │
┌───────────────▼─────────────────────┐
│   Auth.Application (Aplicação)      │
│   Commands, Validators, DTOs        │
└───────────────┬─────────────────────┘
                │
┌───────────────▼─────────────────────┐
│   Auth.Domain (Domínio)             │
│   Entities, Interfaces              │
└───────────────┬─────────────────────┘
                ▲
┌───────────────┴─────────────────────┐
│   Auth.Infrastructure               │
│   Repositories, Services            │
└─────────────────────────────────────┘
```

**Padrões Utilizados:**
- ✅ Clean Architecture
- ✅ CQRS (MediatR)
- ✅ Repository Pattern
- ✅ Pipeline Behavior

---

## 🛠️ Stack Tecnológico

| Categoria | Tecnologia |
|-----------|------------|
| **Framework** | .NET 10, C# 14.0 |
| **Banco de Dados** | MongoDB 6.0+ |
| **Padrões** | CQRS, Repository, Clean Architecture |
| **Validação** | FluentValidation 11.9 |
| **Mediator** | MediatR 12.4 |
| **Documentação** | Scalar, OpenAPI 3.0 |
| **Segurança** | BCrypt.Net-Next 4.0, JWT |

---

## 📝 Roadmap

### v1.1 (Em Breve)
- [x] Login com JWT
- [x] Refresh Token
- [x] Logout

### v1.2 (Planejado)
- [ ] Confirmação de email
- [ ] Recuperação de senha
- [ ] Perfil de usuário

### v2.0 (Futuro)
- [ ] Autenticação de dois fatores (2FA)
- [ ] OAuth2 / OpenID Connect
- [ ] Rate limiting
- [ ] Logging estruturado (Serilog)

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 📞 Contato

**Autor:** [@CLJmellem](https://github.com/CLJmellem)

**Issues:** [Reportar problema](https://github.com/CLJmellem/AuthenticationAPI/issues)

---

**Última atualização:** Janeiro 2024 | **Versão:** v1.0
