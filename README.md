# 🛒 Minha Compra

> Assistente pessoal de compras, desenvolvido com abordagem mobile-first para organizar itens, quantidades e valores de uma compra.

[![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)](#status)
[![Versão](https://img.shields.io/badge/versão-V1.0.0-blue)](#roadmap)
[![Mobile](https://img.shields.io/badge/mobile--first-16a34a)](#sobre-o-projeto)
[![License](https://img.shields.io/badge/license-MIT-green)](#licença)

---

## Sobre o projeto

**Minha Compra** é uma aplicação web pessoal criada para simplificar a organização das compras do dia a dia.

A proposta é substituir uma lista de compras tradicional por uma interface objetiva, permitindo registrar produtos, preços e quantidades e acompanhar o valor total da compra em tempo real.

O projeto foi pensado com abordagem **mobile-first**, priorizando telas pequenas, interação por toque e baixa complexidade operacional.

## Funcionalidades atuais

- 🔎 Pesquisa de produtos
- ➕ Adição rápida de produtos
- 💰 Cadastro de preço unitário
- 🔢 Controle de quantidade
- 🧮 Cálculo automático por produto
- 💵 Total automático da compra
- 🗑️ Remoção de produtos
- 💾 Persistência local com `localStorage`
- 📱 Interface responsiva
- 🌐 Execução diretamente no navegador

## Tecnologias

- HTML5
- CSS3
- JavaScript
- LocalStorage
- GitHub Pages

A V1 não depende de backend, banco de dados ou API externa.

## Arquitetura atual

```text
compras/
├── index.html
└── README.md
```

A estrutura reduzida é intencional na V1. A aplicação poderá ser modularizada conforme o crescimento das funcionalidades.

## Modelo de funcionamento

```text
Usuário
   │
   ▼
Interface de compras
   │
   ├── Produto
   ├── Preço
   └── Quantidade
   │
   ▼
Cálculo do total
   │
   ▼
localStorage
```

## Como usar

### Localmente

1. Clone o repositório.
2. Abra a pasta do projeto.
3. Execute o `index.html` no navegador.

### Publicação

O projeto pode ser disponibilizado pelo GitHub Pages, permitindo acesso pelo navegador de computadores e smartphones.

## Roadmap

### V1 — Lista básica

- [x] Interface mobile-first
- [x] Adicionar produtos
- [x] Informar preço
- [x] Alterar quantidade
- [x] Calcular total
- [x] Remover produtos
- [x] Persistência local

### V2 — Catálogo inteligente

- [ ] Catálogo de produtos
- [ ] Pesquisa com sugestões
- [ ] Categorias
- [ ] Ícones por categoria
- [ ] Preenchimento rápido

### V3 — Controle de compras

- [ ] Marcar itens como comprados
- [ ] Orçamento da compra
- [ ] Indicador de orçamento utilizado
- [ ] Valor restante
- [ ] Separação entre itens comprados e pendentes

### V4 — Histórico

- [ ] Compras finalizadas
- [ ] Histórico por data
- [ ] Comparação de valores
- [ ] Evolução dos gastos

### V5 — Recursos avançados

- [ ] Comparação de preços
- [ ] Múltiplos estabelecimentos
- [ ] Exportação
- [ ] Compartilhamento
- [ ] PWA

## Privacidade

Na versão atual, os dados são armazenados localmente no navegador por meio do `localStorage`.

Não há cadastro de usuário, servidor próprio ou envio da lista para uma API externa na V1.

Caso sejam adicionados recursos de conta, sincronização ou armazenamento remoto, deverão ser definidos controles específicos de segurança e privacidade.

## Status

🚧 **V1.0.0 — Em desenvolvimento**

A base funcional está implementada e preparada para evoluções incrementais.

## Licença

Este projeto está licenciado sob a **MIT License**, conforme os termos definidos no arquivo `LICENSE` do repositório.

## Autor

Desenvolvido por **Bruno Silva**.

GitHub: `eubruno-coder`

---

**Projeto:** Minha Compra  
**Categoria:** Aplicação web / produtividade pessoal  
**Versão atual:** V1.0.0  
**Status:** Em desenvolvimento contínuo
