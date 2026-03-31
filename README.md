# Repositorio etapa 5
# 📦 AXT Stock Manager

## Status do Projeto
🚧 **Em Desenvolvimento**

---

## 🛠️ Tecnologias Utilizadas

- **Java** — Linguagem principal de desenvolvimento
- **NetBeans IDE** — Ambiente de desenvolvimento integrado
- **Java Swing** — Biblioteca para criação da interface gráfica desktop
- **MySQL** — Banco de dados relacional
- **MySQL Workbench** — Ferramenta de modelagem e administração do banco de dados
- **JDBC** — Conector Java para comunicação com o banco de dados
- **GitHub** — Controle de versionamento e repositório remoto
- **Git** — Sistema de versionamento distribuído

---

## 👨‍💻 Time de Desenvolvedores

| Nome | Função |
|------|--------|
| Juan Matheus | Desenvolvedor Full Stack |

---

## 🎯 Objetivo do Software

O **AXT Stock Manager** é um sistema desktop desenvolvido para gerenciar o estoque de uma empresa de forma eficiente e organizada. O software permite o controle completo de produtos, entradas e saídas de mercadorias, cadastro de fornecedores e geração de relatórios, proporcionando ao gestor uma visão clara e atualizada do estoque em tempo real.

---

## ⚙️ Funcionalidades do Sistema

### Autenticação
- Login com usuário e senha
- Controle de perfis de acesso (Administrador e Operador)

### Gestão de Produtos
- Cadastro de novos produtos com código, nome, descrição e unidade
- Edição e inativação de produtos existentes
- Associação de produto a categoria e fornecedor
- Definição de preço de custo, preço de venda e estoque mínimo

### Gestão de Categorias
- Cadastro e edição de categorias de produtos

### Gestão de Fornecedores
- Cadastro de fornecedores com CNPJ, telefone e e-mail
- Edição e consulta de fornecedores cadastrados

### Controle de Estoque
- Registro de entradas de mercadorias
- Registro de saídas de mercadorias
- Atualização automática da quantidade em estoque
- Alerta visual de produtos com estoque abaixo do mínimo

### Dashboard
- Visão geral dos produtos cadastrados
- Indicador de produtos com estoque baixo
- Histórico recente de movimentações

### Relatórios e Consultas
- Consulta de movimentações por produto e período
- Listagem de produtos por categoria
- Relatório de estoque atual

---

## 🗄️ Banco de Dados

- **SGBD:** MySQL 8.x
- **Nome do banco:** `axt_stockmanager`
- **Tabelas:** `categorias`, `fornecedores`, `produtos`, `usuarios`, `movimentacoes`

---

> Projeto desenvolvido como parte do **Projeto Integrador** do curso de **Desenvolvimento de Sistemas** — SENAC
