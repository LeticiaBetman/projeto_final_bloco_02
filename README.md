# 💊 Projeto Final Bloco 02 — E-commerce de Farmácia (NestJS)

## 📌 Objetivo
Desenvolver um **Sistema de Comércio Eletrônico (E-commerce)** para uma farmácia utilizando **NestJS**, baseado no projeto Blog Pessoal, aplicando os conceitos estudados no módulo.  

A aplicação busca oferecer uma solução personalizada para atender às necessidades de uma empresa farmacêutica, como:
- Gerenciamento de categorias de medicamentos
- Organização de estoque
- Otimização de vendas e atendimento ao cliente
- Conformidade com regulamentações do setor

---

## 📋 Requisitos do Projeto

### Funcionalidade Principal
- **Recurso:** `Categoria`
- **CRUD completo** do recurso Categoria, contendo os **6 métodos**:
  - `POST` → Criar categoria
  - `GET` → Listar todas as categorias
  - `GET /:id` → Buscar categoria por ID
  - `PUT /:id` → Atualizar categoria
  - `DELETE /:id` → Remover categoria
  - (Extra) Buscar categoria por nome
    
---

## 🛠️ Tecnologias Utilizadas
- **Node.js** (Runtime)
- **NestJS** (Framework)
- **TypeScript**
- **PostgreSQL** (Banco de dados)
- **TypeORM** (ORM)
- **Insomnia** (Testes de API)
- **Git e GitHub** (Controle de versão)

---

## 📂 Estrutura de Desenvolvimento

### 1️⃣ Primeira Etapa — Configuração do Projeto e Banco de Dados
- Criar repositório no GitHub: `projeto_final_bloco_02`
- Criar projeto NestJS com o mesmo nome
- Conectar o projeto ao repositório
- Criar branch `01_Configurando_Projeto`
- Configurar aplicação e banco de dados
- Testar a conexão
- Atualizar branch no GitHub  
⏱ **Tempo estimado:** 45 minutos

---

### 2️⃣ Segunda Etapa — CRUD de Categoria
- Criar branch `02_CRUD_Categoria`
- Criar CRUD completo para o recurso Categoria
- Testar no Insomnia
- Avaliar conceitos de:
  - Entity
  - Service
  - Controller
- Atualizar branch no GitHub

---

## 🚀 Como Executar o Projeto

### 📌 Pré-requisitos
- Node.js instalado
- PostgreSQL configurado
- Git instalado

---

## 📌 Rotas do CRUD Categoria
| Método | Endpoint                | Descrição                          |
| ------ | ----------------------- | ----------------------------------- |
| POST   | `/categoria`            | Criar nova categoria               |
| GET    | `/categoria`            | Listar todas as categorias         |
| GET    | `/categoria/:id`        | Buscar categoria por ID            |
| GET    | `/categoria/nome/:nome` | Buscar categoria por nome          |
| PUT    | `/categoria/:id`        | Atualizar categoria por ID         |
| DELETE | `/categoria/:id`        | Remover categoria por ID           |

---

### 🛠️ Passos
```bash
# Clonar repositório
git clone https://github.com/seuusuario/projeto_final_bloco_02.git

# Acessar pasta do projeto
cd projeto_final_bloco_02

# Instalar dependências
npm install

# Rodar o projeto
npm run start:dev
