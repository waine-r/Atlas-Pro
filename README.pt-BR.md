<div align="center">

<img src="assets/logo_atlas_pro.png" alt="Atlas Pro" width="320" />

### Orçamentos, contratos e finanças profissionais — sem complicação

O **Atlas Pro** é um SaaS web que ajuda prestadores de serviço e pequenas empresas do Brasil a criar orçamentos, contratos e recibos, e a gerir o financeiro — tudo num lugar só.

🌐 **[atlaspro.grupowainer.com.br](https://atlaspro.grupowainer.com.br)**

[![No ar](https://img.shields.io/badge/status-no%20ar%20em%20produção-16a34a?style=flat-square)](https://atlaspro.grupowainer.com.br)
![React](https://img.shields.io/badge/React-19-1B4FBF?style=flat-square&logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-3c873a?style=flat-square&logo=node.js&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ecf8e?style=flat-square&logo=supabase&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-pagamentos-635bff?style=flat-square&logo=stripe&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-instalável-5a0fc8?style=flat-square)

🇧🇷 Português · **🇺🇸 [Read in English](README.md)**

</div>

---

> **Nota:** Esta é uma vitrine pública de um produto real, em produção. O código-fonte é proprietário e fica num repositório privado.

## ✨ O que faz

O Atlas Pro transforma o fluxo bagunçado de planilha-e-Word das pequenas empresas de serviço num processo limpo e guiado: cadastre a empresa uma vez, adicione clientes e serviços, e gere documentos profissionais em segundos — com o financeiro acompanhado automaticamente.

### Documentos
- **Orçamentos** com numeração anual automática, itens de serviço e funil de status (pendente → vendido → cancelado)
- **Contratos** vinculados aos orçamentos
- **Recibos** vinculados a orçamentos e contratos
- **Prestações de contas** e **listas de materiais**
- Todo documento exporta um **PDF profissional com sua marca**

### Financeiro
- Fluxo de caixa, DRE e lucro por contrato
- Despesas por categoria, outras receitas e receita por canal de aquisição
- Painéis em tempo real e relatórios exportáveis

### Gestão do negócio
- Cadastro de clientes com validação de CPF/CNPJ e canal de aquisição
- Catálogo de serviços com preço sugerido
- Perfil da empresa com logo e assinatura em todos os PDFs

### Crescimento & plataforma
- **Sistema de indicação** com códigos por usuário e bônus automático
- **Promoções e cupons** — dias grátis na assinatura ("paga primeiro, grátis depois")
- **7 dias grátis** → planos mensal/anual via **Stripe**
- **Painel administrativo**: usuários, assinaturas, avisos, promoções
- **PWA instalável**, ótimo no celular
- **Conforme a LGPD**: consentimento, política de privacidade e fluxo de descadastro

## 🛠️ Tecnologias

| Camada | Tecnologia |
|--------|-----------|
| Frontend | React + Vite, publicado na Vercel |
| Backend | Node.js + Express, publicado no Render |
| Banco | Supabase (PostgreSQL) com Row-Level Security |
| Autenticação | Supabase Auth (email + senha, confirmação de email, JWT com renovação automática) |
| Pagamentos | Stripe (assinaturas, webhooks, portal do cliente) |
| Email | Brevo (emails transacionais) |
| PDF | React-PDF, com code-splitting para um bundle inicial enxuto |
| PWA | Service Worker + Web App Manifest |

## 🏗️ Arquitetura em resumo

```
React (Vercel)  ──►  API Express (Render)  ──►  Supabase (PostgreSQL + Auth)
                          │
                          ├──►  Stripe        (assinaturas & webhooks)
                          └──►  Brevo         (email transacional)
```

- **Multi-inquilino e seguro por design:** toda requisição é autenticada por JWT e toda consulta é restrita ao dono dos dados, com o Row-Level Security do PostgreSQL como segunda camada — nenhum acesso cruzado entre contas.
- **Pagamentos resilientes:** os webhooks do Stripe controlam o estado da assinatura, com re-tentativas e períodos de carência para sobreviver ao cold start.

## 📸 Telas

> _Coloque suas capturas de tela na pasta `assets/` que elas aparecem aqui._

| Painel | PDF de Orçamento | Financeiro |
|--------|------------------|------------|
| ![Painel](assets/screenshot-dashboard.png) | ![Orçamento](assets/screenshot-quote.png) | ![Financeiro](assets/screenshot-finance.png) |

## 👤 Autor

Desenvolvido de ponta a ponta por **Herik Lima** — [Wainer Engenharia e Automação](https://atlaspro.grupowainer.com.br).
De uma ferramenta desktop em Python a um SaaS web completo (React + Node + Supabase + Stripe).

---

<div align="center">
<sub>© Atlas Pro — Todos os direitos reservados. Repositório vitrine; o código-fonte é privado.</sub>
</div>
