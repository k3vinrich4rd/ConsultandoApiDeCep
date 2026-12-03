# Consultando API de CEP (front-end)
> 📘 Repositório de estudo · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

## O que pratiquei aqui
- Consumir a API ViaCEP com `fetch` quando o campo CEP perde o foco
- Preencher os campos do formulário com o JSON de resposta (`showData`)
- Layout com Bootstrap

## Stack
- HTML · JavaScript · Bootstrap 5 (npm)

## Como rodar
```bash
npm install
```
Depois abra `index.html` no navegador.

## Por onde começar a ler
- [`src/js/main.js`](src/js/main.js) — busca e preenchimento do CEP
- [`index.html`](index.html) — formulário

## O que eu faria diferente hoje
- Tratar CEP inválido e erro de rede, e validar o formato antes de chamar a API.
- Separar a chamada da API do DOM para poder testá-la.
