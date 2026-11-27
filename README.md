# Sistema de Pedidos Nob

Sistema de pedidos e controle de produção desenvolvido para a **Nob Multisports**, criado para acompanhar de perto cada etapa de fabricação de coletes, camisas, calças e outros itens.

🔗 **Demo online:** https://ssabrinart-hue.github.io/sistema-pedidos/

## O problema

A fábrica recebe pedidos de dois tipos: **pedidos grandes**, de lojistas, clubes e escolas, e **pedidos pequenos**, vindos do site da Nob Multisports. Acompanhar tudo isso em conversas e anotações soltas dificultava saber em que etapa cada pedido estava.

## A solução

Um sistema web que centraliza os pedidos e mostra, em tempo real, o andamento de cada um na produção.

## Funcionalidades

- Cadastro de pedidos com cliente, produto, tamanho, cor e quantidade
- Controle de valor unitário, frete, prazo de entrega e total do pedido
- Marcação de produto personalizado, com campo de instruções para a produção (arte, cores, posição do silk)
- Aba **Produção** para acompanhar cada pedido pelas etapas: encaixe, corte, marcação, silk, acabamento e pronto
- Busca por cliente ou produto
- **Relatório** dos pedidos
- Sincronização em tempo real: o que é alterado em um dispositivo aparece nos outros
- Interface responsiva, com tema claro e escuro

## Tecnologias

- HTML, CSS e JavaScript (arquivo único, sem necessidade de instalação)
- Firebase, para armazenamento e sincronização em tempo real
- Desenvolvido com o apoio do Claude (Anthropic)
- Hospedagem no GitHub Pages

## Como usar

Acesse o link da demo acima. Clique em **Novo pedido**, preencha cliente e produto (campos obrigatórios) e salve. Se o pedido for enviado para a produção, ele aparece na aba **Produção**, onde a etapa pode ser atualizada conforme o item avança na fábrica.

## Autora

Sabrina, Nob Multisports. [GitHub](https://github.com/Ssabrinart-Hue)
