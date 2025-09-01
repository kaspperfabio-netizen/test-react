---
description: Repository Information Overview
alwaysApply: true
---

# React Admin Dashboard API

## Resumo
API backend para um painel administrativo React, fornecendo endpoints para gerenciamento de usuários, produtos, pedidos e estatísticas. Construído com Express e TypeScript, este projeto serve como backend para uma interface de administração.

## Estrutura
- **src/**: Código-fonte principal da aplicação
  - **api/**: Rotas e controladores da API
  - **data/**: Dados mockados para a aplicação
  - **interfaces/**: Definições de tipos TypeScript
- **test/**: Testes automatizados
- **public/**: Arquivos estáticos

## Linguagem & Runtime
**Linguagem**: TypeScript
**Versão**: ESNext (conforme tsconfig.json)
**Sistema de Build**: TypeScript Compiler (tsc)
**Gerenciador de Pacotes**: npm

## Dependências
**Dependências Principais**:
- express: ^4.18.2 - Framework web
- cors: ^2.8.5 - Middleware para CORS
- dotenv: ^16.3.1 - Carregamento de variáveis de ambiente
- helmet: ^7.1.0 - Segurança para aplicações Express
- morgan: ^1.10.0 - Logger de requisições HTTP

**Dependências de Desenvolvimento**:
- typescript: ^5.3.2
- ts-node: ^10.9.1
- nodemon: ^3.0.1
- jest: ^29.7.0
- ts-jest: ^29.1.1
- supertest: ^6.3.3
- eslint: ^8.54.0

## Build & Instalação
```bash
# Instalação de dependências
npm install

# Desenvolvimento com hot-reload
npm run dev

# Build para produção
npm run build

# Iniciar aplicação
npm start

# Executar testes
npm test

# Verificação de tipos
npm run typecheck

# Lint
npm run lint
```

## Deploy
**Plataforma**: Vercel
**Configuração**: vercel.json com redirecionamentos para /api

## Testes
**Framework**: Jest com ts-jest
**Localização dos Testes**: diretório /test
**Convenção de Nomenclatura**: *.test.ts
**Configuração**: jest.config.js
**Comando de Execução**:
```bash
npm test
```

## Endpoints Principais
- **/users**: Lista de usuários
- **/products**: Lista de produtos
- **/orders**: Lista de pedidos
- **/posts**: Lista de posts
- **/notes**: Notas com funcionalidade de busca
- **/logs**: Logs do sistema
- **/api/v1**: API versão 1 com endpoints adicionais