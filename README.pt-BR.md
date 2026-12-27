# 🛡️ ARA 5357 · Cronista · Limites Pessoais

[![CI](https://github.com/allyxzs/ara5357/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5357/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5357/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5357/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5357/)

## Sobre
Agent local-first e trilíngue para **Limites Pessoais** no papel de **Cronista**. Conduza o dia: roteiro, boas-vindas e plano B.

- 🛡️ Mapa de limites pessoais
- 🛡️ Diário de limites pessoais
- 🛡️ Perguntas sobre limites pessoais
- 🛡️ Próximos passos em limites pessoais

## Print
![ARA 5357 screenshot](docs/screenshot.png)

## Demonstração
![ARA 5357 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador.

## Privacidade e limites
Tudo roda localmente: os dados ficam no seu navegador (localStorage), sem contas e sem rastreamento. Conteúdo educativo de bem-estar: não faz diagnóstico e não substitui terapia nem acompanhamento profissional. Em crise, procure ajuda profissional ou de emergência.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara5357.cr` with specs in `spec/ara5357_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
