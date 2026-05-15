# Automação com Playwright da API REST ServeRest

Projeto de automação de testes utilizando Playwright para validar os endpoints da API REST pública:

- [https://serverest.dev/](https://serverest.dev/)

## Objetivo

Automatizar cenários de teste da API utilizando Playwright, garantindo:

- validação de status code;
- validação de payload;
- validação de regras de negócio;
- testes positivos e negativos;
- cobertura de endpoints REST.

## Tecnologias utilizadas

- Playwright
- JavaScript
- API REST

## Instalação

Clone o repositório:

```bash
git clone <url-do-repositorio>
```

Instale as dependências:

```bash
<add>
```

## Executando os testes

Executar todos os testes:

```bash
npx playwright test
```

Executar um teste específico:

```bash
npx playwright test nome-do-arquivo.spec.js
```

## Estrutura do projeto

```bash
.
├── tests/
├── fixtures/
├── utils/
├── playwright.config.js
└── package.json
```

## Cenários cobertos

- Cadastro de usuários
- Atualização de usuários
- Listagem de usuários
- Exclusão de usuários
- Cenários inválidos
- Validação de mensagens de erro

## API utilizada

- [https://serverest.dev/](https://serverest.dev/)

## Autor

Projeto criado para o desafio técnico de automação de testes de API, por Juliana Brandão.

