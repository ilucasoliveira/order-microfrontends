# Mesa de Casa · pedidos com micro front-ends

Sistema de pedidos de restaurante dividido em **três aplicações Next.js independentes**, unidas no navegador com **Module Federation**. O cliente vê o cardápio, adiciona porções e acompanha a quantidade e o total do pedido em reais.

Exercício do curso da EBAC sobre arquitetura de micro front-ends.

## Funcionalidades

- Cardápio com pratos, descrição e preço.
- Pedido que agrupa porções repetidas e calcula o total.
- Cada parte roda sozinha ou integrada na mesma tela.
- Layout responsivo: em telas estreitas, o pedido desce para baixo do cardápio.

## Arquitetura

| Aplicação | Porta | O que faz |
|---|---:|---|
| `container` | 3000 | Monta a tela e carrega os dois remotos com `React.lazy` e `Suspense` |
| `cardapio` | 3001 | Expõe o componente `Cardapio` e emite o prato escolhido |
| `pedido` | 3002 | Expõe o componente `Pedido`, agrupa porções e soma o total |

As aplicações não compartilham estado. O Cardápio dispara um `CustomEvent` chamado `mesa:adicionar-prato` em `window`, com `id`, `name`, `description` e `cents` (preço em centavos, inteiro, para evitar erro de arredondamento). O Pedido escuta esse evento, valida os campos e atualiza o próprio estado. O contrato do evento e a formatação de moeda ficam em `shared/contract.js`, usado pelos dois lados.

O container busca o `remoteEntry.js` de cada remoto. As variáveis `CARDAPIO_URL` e `PEDIDO_URL` permitem apontar para outros endereços.

## Tecnologias

- Next.js 14 (Pages Router) e React 18
- Module Federation com `@module-federation/nextjs-mf` e Webpack 5
- npm workspaces, `concurrently` e `cross-env`

## Como rodar

Requisitos: Node.js 22 ou 24 e npm.

```bash
npm ci
npm run dev
```

Abra http://localhost:3000. A primeira abertura demora um pouco, porque os três projetos compilam juntos.

Para rodar uma aplicação sozinha:

```bash
npm run dev -w cardapio
npm run dev -w pedido
npm run dev -w container
```

Para gerar a versão de produção, use `npm run build -w <app>` e depois `npm run start -w <app>` em cada uma.

### Testar o Pedido isolado

Com o Pedido aberto em http://localhost:3002, rode no console do navegador:

```js
window.dispatchEvent(new CustomEvent('mesa:adicionar-prato', {
  detail: { id: 'teste', name: 'Prato de teste', cents: 1000 }
}))
```

O Pedido deve mostrar uma unidade e R$ 10,00.

## Estrutura

```text
apps/
  container/   # aplicação que junta as partes
  cardapio/    # remoto do cardápio
  pedido/      # remoto do pedido
shared/
  config.cjs   # configuração do Module Federation
  contract.js  # nome do evento e formatação de moeda
  base.css     # estilos comuns
```

## Autor

Feito por **Lucas de Oliveira**, desenvolvedor back-end Python.

[ilucasoliveira.dev](https://ilucasoliveira.dev) · [LinkedIn](https://www.linkedin.com/in/ilucasoliveira/) · [GitHub](https://github.com/ilucasoliveira)
