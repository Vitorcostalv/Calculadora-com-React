# Calculadora com React

Aplicação de estudo sobre componentes, estado com `useState` e eventos de clique. Permite digitar números e operadores com botões, limpar a expressão, apagar caracteres e calcular o resultado.

## Executar

A aplicação está na pasta [calculadora-react](calculadora-react). Requer Node.js e npm; o projeto utiliza React 18, Vite 5 e CSS.

```sh
cd calculadora-react
npm ci
npm run dev
```

Abra o endereço informado pelo Vite. Use `npm run build` para gerar os arquivos de distribuição e `npm run lint` para verificar o código.

O componente principal está em [src/App.jsx](calculadora-react/src/App.jsx). O protótipo utiliza `eval` para calcular expressões geradas pelos botões; não o use para avaliar entradas não confiáveis. É um estudo, não uma calculadora financeira ou científica.
