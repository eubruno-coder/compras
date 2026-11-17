# 🛒 Minha Compra

> Aplicação web mobile-first para organizar uma lista de compras, acompanhar quantidades e calcular valores em tempo real.

[![Status](https://img.shields.io/badge/status-V1.0.0-blue)](#status)
[![Mobile](https://img.shields.io/badge/mobile--first-16a34a)](#experiência-de-uso)
[![PWA](https://img.shields.io/badge/PWA-suporte%20inicial-5A0FC8)](#instalação-e-uso)
[![Stack](https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20JavaScript-yellow)](#tecnologias)

---

## Objetivo

O **Minha Compra** é um assistente pessoal para organizar itens de uma compra diretamente no navegador. A aplicação substitui anotações dispersas por uma lista interativa com preço unitário, quantidade, subtotal e total geral.

A interface foi desenhada para uso em smartphones, com controles grandes, leitura rápida e fluxo simplificado.

## Funcionalidades implementadas

- Pesquisa de produtos já adicionados à lista.
- Catálogo inicial de produtos comuns.
- Inclusão de produtos personalizados.
- Registro de preço unitário.
- Ajuste de quantidades.
- Cálculo automático de subtotal por item e total da compra.
- Marcação de itens comprados.
- Remoção de produtos.
- Persistência local com `localStorage`.
- Interface responsiva com foco em dispositivos móveis.
- Manifesto PWA e registro de Service Worker para suporte inicial à instalação e cache.

## Experiência de uso

O fluxo principal é:

```text
Abrir aplicação
      │
      ▼
Pesquisar ou adicionar produto
      │
      ▼
Informar preço unitário
      │
      ▼
Ajustar quantidade
      │
      ▼
Acompanhar subtotais e total
      │
      ▼
Marcar itens comprados
```

## Tecnologias

- HTML5
- CSS3
- JavaScript Vanilla
- Web Storage API (`localStorage`)
- Web App Manifest
- Service Worker
- GitHub Pages

Não há backend, banco de dados remoto ou sincronização entre dispositivos na versão atual.

## Arquitetura atual

```text
compras/
├── index.html          # Interface, estilos e lógica da aplicação
├── manifest.json       # Metadados para instalação como PWA
├── sw.js               # Cache da aplicação e suporte offline inicial
├── icons/
│   ├── icon-192.svg
│   └── icon-512.svg
└── README.md
```

A V1 mantém HTML, CSS e JavaScript no mesmo arquivo para reduzir a complexidade de implantação. A separação em módulos pode ser considerada quando houver crescimento funcional que justifique a mudança.

## Persistência e funcionamento offline

Os itens são armazenados no `localStorage` do navegador. Isso significa que:

- os dados permanecem no mesmo navegador e dispositivo;
- limpar os dados do site pode apagar a lista;
- a lista não é sincronizada automaticamente entre celulares ou computadores;
- não existe conta de usuário ou cópia de segurança em servidor.

O Service Worker mantém um cache básico da aplicação e pode atender parte das solicitações após uma primeira visita com conexão. A experiência offline deve ser validada em cada navegador e não substitui uma estratégia de backup dos dados.

## Instalação e uso

### Acessar a aplicação

Abra o site publicado pelo GitHub Pages ou execute a aplicação em um servidor HTTP local.

### Instalar como aplicativo

Em navegadores compatíveis, utilize a opção de instalação/adicionar à tela inicial. A disponibilidade depende do navegador, do sistema operacional e das condições de segurança da origem.

### Uso local

1. Clone o repositório.
2. Abra a pasta em um servidor HTTP local.
3. Acesse o endereço local pelo navegador.

O Service Worker não funciona de forma completa ao abrir o arquivo diretamente por `file://`.

## Privacidade

A aplicação mantém a lista no armazenamento local do navegador. Os dados não são enviados a uma API própria nesta versão.

Evite utilizar o aplicativo em dispositivos compartilhados sem proteção de acesso. Não há autenticação, criptografia de dados locais ou sincronização remota implementadas.

## Limitações conhecidas

- Sem backend e sem sincronização entre dispositivos.
- Sem histórico de compras finalizadas.
- Sem exportação ou compartilhamento da lista.
- Sem catálogo remoto ou atualização centralizada de produtos.
- Os dados locais dependem do navegador e podem ser removidos pelo usuário ou pelo sistema.

## Roadmap

### V1 — Lista de compras
- [x] Adicionar produtos
- [x] Produtos personalizados
- [x] Preço unitário e quantidade
- [x] Cálculo de subtotais e total
- [x] Marcação de itens comprados
- [x] Persistência local
- [x] Interface mobile-first

### V1.1 — Experiência e confiabilidade
- [ ] Separar lógica e apresentação em módulos
- [ ] Adicionar testes para cálculos e persistência
- [ ] Revisar estratégia de cache e atualização do Service Worker
- [ ] Melhorar acessibilidade e mensagens de estado

### V2 — Organização
- [ ] Categorias de produtos
- [ ] Catálogo configurável
- [ ] Sugestões de preenchimento
- [ ] Orçamento da compra

### V3 — Histórico
- [ ] Finalização de compras
- [ ] Histórico por data
- [ ] Comparação de valores
- [ ] Exportação e compartilhamento

### V4 — Sincronização
- [ ] Avaliar backend e banco de dados
- [ ] Autenticação, se necessária
- [ ] Sincronização entre dispositivos
- [ ] Política de privacidade e backup

## Status

**V1.0.0 — aplicação funcional em evolução.** A versão atual atende ao fluxo básico de lista de compras local. Recursos de conta, nuvem e histórico permanecem planejados.

## Licença

Consulte o arquivo `LICENSE` do repositório para os termos aplicáveis.

## Autor

Desenvolvido por **Bruno Silva**.

GitHub: [eubruno-coder](https://github.com/eubruno-coder)

---

**Projeto:** Minha Compra  
**Categoria:** Aplicação web / Produtividade pessoal  
**Versão:** V1.0.0  
**Status:** Em evolução
