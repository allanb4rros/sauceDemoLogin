<div align="center">
  <h1>Automação de Testes com Playwright e Cucumber</h1>
</div>

<p align="center">
  <img src="https://img.shields.io/badge/Playwright-1.44.1-45ba4b?style=for-the-badge&logo=playwright" />
  <img src="https://img.shields.io/badge/Cucumber-10.8.0-23be23?style=for-the-badge&logo=cucumber" />
  <img src="https://img.shields.io/badge/Node.js-%3E%3D18-339933?style=for-the-badge&logo=node.js" />  <img src="https://img.shields.io/badge/License-ISC-blue?style=for-the-badge" />
</p>

---

# Sauce Demo – Testes E2E com Playwright e Cucumber

## Visão Geral

Este projeto contém testes end-to-end (E2E) para o site Sauce Demo, utilizando Playwright, Cucumber e o padrão Page Object Model (POM). Ele segue a abordagem BDD com sintaxe Gherkin e possui pipeline automatizado via GitHub Actions, que executa os testes e gera relatórios completos em HTML.

---


## Tecnologias Utilizadas

| Tecnologia | Descrição |
|-----------|-----------|
| Node.js | Ambiente JavaScript (18+) |
| Playwright | Automação de navegadores |
| Cucumber.js | BDD com Gherkin |
| Multiple Cucumber HTML Reporter | Relatórios HTML |
| Page Object Model | Organização de seletores e interações |
| GitHub Actions | CI/CD automatizado |

---

## 📋 Pré-requisitos

- Node.js 18+
- npm
- Git

### Verificar versões instaladas

```bash
node --version
npm --version
git --version
```

---

## 🔁 Clonando o Projeto

git clone <repository-url>
cd sauceDemoLogin

---

### Tags Disponíveis

As tags utilizadas nos cenários são:

| Tag | Descrição |
|-----|-----------|
| `@smoke` | Testes críticos de funcionalidade básica |
| `@positivo` | Testes com dados válidos |
| `@negativo` | Testes com dados inválidos ou cenários de erro |
| `@credenciais-invalidas` | Testes com credenciais inválidas |
| `@campos-vazios` | Testes com campos vazios |

## Adicionando Novos Testes

Para adicionar novos testes:

1. Crie um novo arquivo `.feature` na pasta `features/`
2. Implemente os step definitions no diretório `features/support/steps/`
3. Adicione os page objects necessários no diretório `features/support/pages/`
4. Execute os testes com `npm test` ou `npm run test:report`

---
