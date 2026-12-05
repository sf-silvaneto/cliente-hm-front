# 🏥 Clínica HM: Frontend

Interface web do sistema de **prontuário eletrônico** da Clínica HM, com cadastro de pacientes e médicos, gestão de prontuários e autenticação de administradores. O projeto tem foco em usabilidade, segurança e adequação à **LGPD**.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

> Projeto acadêmico (Ciência da Computação, UnP). O backend em Java/Spring Boot está em **[cliente-hm-back](https://github.com/sf-silvaneto/cliente-hm-back)**.

## ✨ Funcionalidades

- 🔐 **Autenticação**: login, cadastro e recuperação de senha, com rotas protegidas
- 👤 **Pacientes**: cadastro, listagem, edição e detalhes (validação de CPF, alergias e comorbidades)
- 🩺 **Médicos**: cadastro com CRM e especialidade, ativação e inativação
- 📋 **Prontuários**: consultas, exames, procedimentos e encaminhamentos em um só histórico
- 📊 **Dashboard** e páginas legais (Termos de Uso e Política de Privacidade)

## 🛠️ Tecnologias

React 18 · TypeScript · Vite · Tailwind CSS · React Router · React Hook Form + Zod (validação) · Axios · Vitest + Testing Library

## 📁 Estrutura

```
src/
├── components/   # Componentes de UI e formulários do prontuário
├── pages/        # Telas: auth, dashboard, paciente, médico, prontuário
├── routes/       # Rotas públicas e protegidas
├── services/     # Comunicação com a API (Axios)
├── types/        # Tipagens TypeScript
└── data/         # Listas auxiliares (UFs, especialidades)
```

## 🚀 Como executar

```bash
npm install
# opcional: defina a URL da API (padrão http://localhost:8080/api)
echo "VITE_API_URL=http://localhost:8080/api" > .env
npm run dev
```

## 👤 Autor

**Silvestre Fernandes**: [LinkedIn](https://www.linkedin.com/in/silvestrefernandes/) · [GitHub](https://github.com/sf-silvaneto)

Licença [MIT](./LICENSE).
