# 📘 Guia Easypanel Schema para IAs

Este documento ensina como gerar schemas JSON válidos para deploy no Easypanel.

---

## 🎯 Objetivo

Quando um usuário pedir para criar um schema Easypanel, você deve gerar um JSON válido que pode ser importado diretamente no Easypanel via "Create from Schema".

---

## 📐 Estrutura Base do Schema

```json
{
  "services": [
    {
      "type": "app|postgres|mysql|mariadb|mongo|redis",
      "data": { ... }
    }
  ]
}
```

---

## 📦 Tipos de Serviços

### 1. App (Aplicação)

```json
{
  "type": "app",
  "data": {
    "projectName": "nome-do-projeto",
    "serviceName": "nome-do-servico",
    "source": {
      "type": "image",
      "image": "usuario/imagem:tag"
    },
    "env": "VAR1=valor1\nVAR2=valor2",
    "deploy": {
      "replicas": 1,
      "command": null,
      "zeroDowntime": true
    },
    "domains": [
      {
        "host": "$(EASYPANEL_DOMAIN)",
        "https": true,
        "port": 3000,
        "path": "/",
        "wildcard": false,
        "internalProtocol": "http"
      }
    ]
  }
}
```

#### Campos do App:

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `projectName` | string | ✅ | Nome do projeto no Easypanel |
| `serviceName` | string | ✅ | Nome único do serviço |
| `source.type` | string | ✅ | Sempre `"image"` para Docker |
| `source.image` | string | ✅ | Imagem Docker (ex: `nginx:latest`) |
| `env` | string | ❌ | Variáveis de ambiente separadas por `\n` |
| `deploy.replicas` | number | ❌ | Número de réplicas (padrão: 1) |
| `deploy.command` | string|null | ❌ | Comando de inicialização |
| `deploy.zeroDowntime` | boolean | ❌ | Deploy sem downtime |
| `domains` | array | ❌ | Lista de domínios |

#### Campos do Domain:

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `host` | string | Domínio ou `$(EASYPANEL_DOMAIN)` |
| `https` | boolean | Habilitar HTTPS |
| `port` | number | Porta interna da aplicação |
| `path` | string | Path do domínio (geralmente `/`) |
| `wildcard` | boolean | Domínio wildcard |
| `internalProtocol` | string | `http` ou `https` |

---

### 2. PostgreSQL

```json
{
  "type": "postgres",
  "data": {
    "projectName": "nome-do-projeto",
    "serviceName": "postgres",
    "image": "postgres:16",
    "password": "senha-forte-aqui"
  }
}
```

**Host interno:** `{projectName}_{serviceName}:5432`
**Usuário padrão:** `postgres`

---

### 3. MySQL

```json
{
  "type": "mysql",
  "data": {
    "projectName": "nome-do-projeto",
    "serviceName": "mysql",
    "image": "mysql:8",
    "password": "senha-forte-aqui",
    "rootPassword": "senha-root-aqui"
  }
}
```

**Host interno:** `{projectName}_{serviceName}:3306`

---

### 4. MariaDB

```json
{
  "type": "mariadb",
  "data": {
    "projectName": "nome-do-projeto",
    "serviceName": "mariadb",
    "image": "mariadb:10",
    "password": "senha-forte-aqui",
    "rootPassword": "senha-root-aqui"
  }
}
```

---

### 5. MongoDB

```json
{
  "type": "mongo",
  "data": {
    "projectName": "nome-do-projeto",
    "serviceName": "mongo",
    "image": "mongo:7",
    "password": "senha-forte-aqui"
  }
}
```

**Host interno:** `{projectName}_{serviceName}:27017`

---

### 6. Redis

```json
{
  "type": "redis",
  "data": {
    "projectName": "nome-do-projeto",
    "serviceName": "redis",
    "image": "redis:7",
    "password": "senha-forte-aqui"
  }
}
```

**Host interno:** `{projectName}_{serviceName}:6379`

---

## 🔗 Convenção de Nomes Internos

No Easypanel, os serviços são acessíveis internamente pelo padrão:

```
{projectName}_{serviceName}
```

**Exemplos:**
- Projeto `myapp`, serviço `postgres` → Host: `myapp_postgres`
- Projeto `n8n`, serviço `redis_cache` → Host: `n8n_redis_cache`

---

## 🔐 Boas Práticas de Segurança

### 1. Senhas Fortes
- Use senhas de pelo menos 32 caracteres hexadecimais
- Nunca use senhas padrão como `123456` ou `password`
- Gere com: `openssl rand -hex 16`

### 2. Secrets
- Para JWT/Auth secrets, use: `openssl rand -base64 32`
- Nunca exponha secrets em logs ou URLs

### 3. Variáveis de Ambiente
- Use `$(PRIMARY_DOMAIN)` para domínio dinâmico
- Use `$(EASYPANEL_DOMAIN)` para domínio automático

---

## 📝 Variáveis Especiais do Easypanel

| Variável | Descrição |
|----------|-----------|
| `$(PRIMARY_DOMAIN)` | Domínio principal configurado |
| `$(EASYPANEL_DOMAIN)` | Domínio automático do Easypanel |
| `$(PROJECT_NAME)` | Nome do projeto |

---

## ✅ Checklist antes de Gerar

1. [ ] `projectName` consistente em todos os serviços
2. [ ] Senhas únicas e fortes para cada serviço
3. [ ] Hosts internos usando padrão `{project}_{service}`
4. [ ] Portas corretas para cada serviço
5. [ ] Variáveis de ambiente com `\n` como separador
6. [ ] Domínio configurado corretamente

---

## 📚 Exemplos Completos

### Next.js + PostgreSQL + Redis

```json
{
  "services": [
    {
      "type": "app",
      "data": {
        "projectName": "meuapp",
        "serviceName": "web",
        "source": {
          "type": "image",
          "image": "meuusuario/meuapp:latest"
        },
        "env": "DATABASE_URL=postgresql://postgres:a1b2c3d4e5f6@meuapp_postgres:5432/meuapp\nREDIS_URL=redis://:r1e2d3i4s5@meuapp_redis:6379\nNODE_ENV=production",
        "deploy": {
          "replicas": 1,
          "command": null,
          "zeroDowntime": true
        },
        "domains": [
          {
            "host": "$(EASYPANEL_DOMAIN)",
            "https": true,
            "port": 3000,
            "path": "/",
            "wildcard": false,
            "internalProtocol": "http"
          }
        ]
      }
    },
    {
      "type": "postgres",
      "data": {
        "projectName": "meuapp",
        "serviceName": "postgres",
        "image": "postgres:16",
        "password": "a1b2c3d4e5f6"
      }
    },
    {
      "type": "redis",
      "data": {
        "projectName": "meuapp",
        "serviceName": "redis",
        "image": "redis:7",
        "password": "r1e2d3i4s5"
      }
    }
  ]
}
```

### WordPress + MySQL

```json
{
  "services": [
    {
      "type": "app",
      "data": {
        "projectName": "blog",
        "serviceName": "wordpress",
        "source": {
          "type": "image",
          "image": "wordpress:latest"
        },
        "env": "WORDPRESS_DB_HOST=blog_mysql\nWORDPRESS_DB_USER=wordpress\nWORDPRESS_DB_PASSWORD=wp1s2e3c4r5e6t\nWORDPRESS_DB_NAME=wordpress",
        "deploy": {
          "replicas": 1,
          "command": null,
          "zeroDowntime": true
        },
        "domains": [
          {
            "host": "$(EASYPANEL_DOMAIN)",
            "https": true,
            "port": 80,
            "path": "/",
            "wildcard": false,
            "internalProtocol": "http"
          }
        ]
      }
    },
    {
      "type": "mysql",
      "data": {
        "projectName": "blog",
        "serviceName": "mysql",
        "image": "mysql:8",
        "password": "wp1s2e3c4r5e6t",
        "rootPassword": "r0o1t2p3a4s5s"
      }
    }
  ]
}
```

---

## 🚨 Erros Comuns a Evitar

1. **Host interno errado**: Use `{project}_{service}`, não `{service}` sozinho
2. **Porta errada**: Verifique a porta que a aplicação expõe
3. **Env com vírgulas**: Use `\n`, não `,` para separar variáveis
4. **Senhas fracas**: Sempre gere senhas fortes
5. **projectName inconsistente**: Deve ser igual em todos os serviços

---

## 🎯 Template Rápido

Quando o usuário pedir um schema, use este template:

```json
{
  "services": [
    {
      "type": "app",
      "data": {
        "projectName": "PROJETO",
        "serviceName": "SERVICO",
        "source": { "type": "image", "image": "IMAGEM" },
        "env": "VARIAVEIS_AQUI",
        "deploy": { "replicas": 1, "command": null, "zeroDowntime": true },
        "domains": [{
          "host": "$(EASYPANEL_DOMAIN)",
          "https": true,
          "port": PORTA,
          "path": "/",
          "wildcard": false,
          "internalProtocol": "http"
        }]
      }
    }
  ]
}
```

Substitua:
- `PROJETO`: Nome do projeto
- `SERVICO`: Nome do serviço
- `IMAGEM`: Imagem Docker
- `VARIAVEIS_AQUI`: Variáveis de ambiente com `\n`
- `PORTA`: Porta da aplicação
