# 🌿 RaizFinance — Sistema de Monitoramento e Controle Financeiro

> *Monitore seus gastos semanais, mensais e anuais de forma leve, equilibrada e consciente.*

---

## 🍃 Sobre o Projeto
O **RaizFinance** é uma aplicação web moderna de gestão financeira pessoal desenvolvida com foco em UI/UX limpa, responsiva e acolhedora. O sistema foi planejado para ajudar no controle do orçamento através de ciclos temporais (semana, mês e ano), central de comprovantes e controle de dívidas/empréstimos com terceiros.

---

## 🛠️ Tecnologias Utilizadas

### 💻 Frontend (Interface do Usuário)
* **React** (com TypeScript) — Biblioteca para construção de componentes reativos.
* **Tailwind CSS** — Framework CSS utilitário para estilização rápida e responsiva.
* **React Router DOM** — Gerenciamento de rotas e navegação fluida (SPA).
* **Lucide React** — Biblioteca de ícones minimalistas e modernos.
* **Shadcn/ui (Base)** — Componentes de interface acessíveis e customizáveis.

### 🐘 Backend & Banco de Dados (API & Persistência)
* **Laravel (PHP 8.2)** — API RESTful estruturada em contêiner Docker (`app`).
* **Eloquent ORM / PDO** — Camada de abstração e persistência relacional.
* **MySQL 8.0** — Banco de dados relacional em contêiner Docker (`db`, porta `3011:3306`, volume `db_data`).
* **Docker Compose** — Orquestração unificada de `db`, `app` e `web` na rede `raiz_network`.

---

## 🗂️ Estrutura de Pastas do Projeto

```text
finance/
├── CLAUDE.md                 # Especificação viva do projeto
├── docker-compose.yml        # Orquestração (db, app, web)
├── Raiz-finance/             # Frontend React + TypeScript + Vite
│   ├── src/
│   │   ├── components/       # Componentes globais (ex: Sidebar.tsx)
│   │   ├── lib/              # Utilitários compartilhados
│   │   ├── modules/          # Módulos isolados (ex: LoginPage.tsx)
│   │   ├── pages/            # Páginas do sistema (Dashboard, Receipts, Debts)
│   │   ├── routes/           # Configuração de rotas
│   │   ├── App.tsx           # Ponto de entrada das rotas
│   │   └── index.css         # Estilos globais e Tailwind
│   ├── package.json
│   └── vite.config.ts
│
└── finance-back/             # Backend API Laravel (PHP 8.2)
```

---

## 🚀 Como Inicializar o Sistema

### 1. Via Docker Compose (Recomendado — na raiz `finance/`)
```bash
docker compose up -d --build
```
O frontend ficará disponível em `http://localhost:5173`.

### 2. Configurando e Rodando o Frontend localmente (React)
1. Abra o terminal na pasta `Raiz-finance/`.
2. Instale as dependências necessárias:
   ```bash
   npm install
   ```
3. Inicie o servidor de desenvolvimento:
   ```bash
   npm run dev
   ```
4. Acesse no navegador o link fornecido pelo Vite.

---

## 🎨 Identidade Visual (Tema Natureza)
A paleta de cores do RaizFinance foi pensada para transmitir tranquilidade e conforto ao lidar com as temidas finanças:
* **Cor Primária (Fundo e Cards):** Tons de bege e creme (`#f9f6f0`, `#fbf9f4`, `#f0ece1`).
* **Cor Secundária (Acentos e Sidebar):** Tons de verde floresta e sálvia (`#3f5231`, `#4a6b51`, `#e5ebd9`).
* **Cor Terciária (Valores e Detalhes):** Tons de marrom (`#9e734c`, `#dfcfb9`).

---

## 📄 Licença
Este projeto é de uso pessoal e educacional, desenvolvido sob medida para monitoramento financeiro consciente.
