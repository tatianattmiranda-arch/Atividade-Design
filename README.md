# Atelié Aurora — Loja Virtual Streetwear

![Status](https://img.shields.io/badge/status-prot%C3%B3tipo-blue)
![Tecnologias](https://img.shields.io/badge/tecnologias-HTML%20%7C%20CSS%20%7C%20JavaScript-orange)

A **Ateliê Aurora** é uma proposta de loja virtual de roupas streetwear masculinas e femininas. O projeto busca facilitar a experiência de compra dos clientes e ajudar a administração da loja a organizar produtos, estoque e pedidos.

## 1. Dor do negócio local

A loja enfrenta dificuldades no atendimento e na organização das vendas quando depende principalmente de conversas individuais por WhatsApp e de controles manuais. Os clientes precisam perguntar sobre preços, tamanhos, cores e disponibilidade; ao mesmo tempo, a equipe pode ter dificuldade para manter o estoque atualizado, divulgar os produtos disponíveis e acompanhar os pedidos. Esse processo pode gerar demora no atendimento e oportunidades de venda perdidas.

A Ateliê Aurora propõe centralizar a apresentação dos produtos e as principais etapas da compra em uma plataforma, além de oferecer uma área administrativa para apoiar a gestão da loja.

## 2. Objetivos e solução proposta

- Apresentar os produtos em um catálogo digital.
- Permitir pesquisa e filtragem de produtos.
- Exibir fotos, preços, descrições, tamanhos e cores.
- Oferecer sacola/carrinho e fluxo de pedidos.
- Disponibilizar área administrativa para gerenciar produtos, estoque, clientes e pedidos.

## 3. IdeaMap

O IdeaMap utilizado no planejamento do projeto está disponível na pasta `docs/`.

![IdeaMap da Ateliê Aurora](docs/ideamap.webp)

## 4. Requisitos do sistema

### Requisitos funcionais

| Código | Requisito |
|---|---|
| RF01 | Exibir um catálogo de roupas e produtos da loja. |
| RF02 | Permitir pesquisar produtos pelo nome. |
| RF03 | Permitir filtrar produtos por categorias e características disponíveis. |
| RF04 | Exibir fotos, preços e descrições dos produtos. |
| RF05 | Apresentar tamanhos e cores disponíveis para cada produto. |
| RF06 | Permitir adicionar produtos à sacola/carrinho e alterar quantidades. |
| RF07 | Permitir iniciar/finalizar um pedido a partir dos itens selecionados. |
| RF08 | Permitir ao administrador cadastrar produtos. |
| RF09 | Permitir ao administrador editar e excluir produtos. |
| RF10 | Permitir ao administrador consultar e atualizar o estoque. |
| RF11 | Permitir ao administrador visualizar e gerenciar pedidos e clientes. |
| RF12 | Permitir consultar o histórico de pedidos. |

### Requisitos não funcionais

| Código | Requisito |
|---|---|
| RNF01 | A interface deve se adaptar a computadores, tablets e celulares. |
| RNF02 | A navegação deve ser simples e compreensível. |
| RNF03 | O visual deve manter uma identidade relacionada ao estilo streetwear. |
| RNF04 | Os dados dos usuários devem ser tratados com cuidado e protegidos na aplicação. |
| RNF05 | A interface deve apresentar mensagens claras de confirmação e erro. |
| RNF06 | O carregamento das páginas e dos elementos deve ser eficiente. |
| RNF07 | Textos e elementos devem manter contraste adequado para facilitar a leitura. |
| RNF08 | O acesso às funções administrativas deve ser restrito à área de administração. |

### Regras de negócio

- Um produto cadastrado deve possuir, no mínimo, nome, preço, descrição e imagem.
- O produto pode possuir variações de tamanho e cor.
- A quantidade solicitada não deve ultrapassar a quantidade disponível em estoque.

A lista também está separada em [docs/requisitos.md](docs/requisitos.md).

## 5. Arquitetura da informação — Figma

O Sitemap e o User Flow da Ateliê Aurora foram organizados no Figma:

**[Abrir Sitemap e User Flow](https://buffer-narrow-50526935.figma.site/)**

O material representa a organização das páginas e os caminhos de navegação das áreas do cliente e administrativa.

## 6. Protótipo publicado — Base44

**[Acessar a versão temporária da Ateliê Aurora](https://nippy-local-flow-hub.base44.app/)**

Este endereço corresponde à versão de demonstração publicada no Base44.

## 7. Aplicação das 10 Heurísticas de Nielsen

As heurísticas foram consideradas como diretrizes de usabilidade para orientar a interface e os fluxos da Ateliê Aurora:

1. **Visibilidade do status do sistema:** apresentar confirmações e mensagens quando o usuário adiciona itens à sacola ou realiza ações.
2. **Correspondência entre o sistema e o mundo real:** utilizar termos familiares ao público de uma loja, como produto, tamanho, cor, sacola e pedido.
3. **Controle e liberdade do usuário:** permitir revisar a sacola, alterar quantidades e remover itens antes de concluir o pedido.
4. **Consistência e padrões:** manter padrões de cores, botões, menus e organização entre as páginas.
5. **Prevenção de erros:** limitar quantidades conforme o estoque e solicitar informações necessárias antes de concluir ações.
6. **Reconhecimento em vez de memorização:** deixar categorias, filtros, informações dos produtos e opções de navegação visíveis.
7. **Flexibilidade e eficiência de uso:** oferecer pesquisa e filtros para ajudar a encontrar produtos com mais rapidez.
8. **Estética e design minimalista:** priorizar fotos e informações relevantes dos produtos, evitando excesso de elementos.
9. **Ajudar usuários a reconhecer, diagnosticar e recuperar-se de erros:** exibir mensagens objetivas que expliquem o problema e indiquem como corrigi-lo.
10. **Ajuda e documentação:** utilizar rótulos claros e orientações curtas nos pontos em que o usuário precisa realizar uma ação.

Essas práticas foram usadas como critérios de projeto. A validação completa da usabilidade depende de testes com usuários.

## 8. Tecnologias e funcionamento

- **HTML5:** estrutura das páginas.
- **CSS3:** apresentação visual e responsividade.
- **JavaScript:** interações e comportamentos da interface.
- **Base44:** publicação da demonstração temporária.

No protótipo desenvolvido em HTML, CSS e JavaScript, os dados de demonstração podem ser armazenados no navegador. Isso não representa, por si só, um banco de dados remoto ou um sistema de pagamentos real.

## 9. Organização do repositório

```text
Atividade-Design/
├── README.md
└── docs/
    ├── ideamap.webp
    ├── requisitos.md
    └── heuristicas.md
```

## 10. Repositório

Código-fonte e documentação: **[GitHub — Atividade-Design](https://github.com/tatianattmiranda-arch/Atividade-Design)**

## 11. Colaboração

Para concluir a etapa de colaboração, o proprietário do repositório deve acessar **Settings → Collaborators → Add people**, pesquisar o usuário GitHub do professor e enviar o convite. O convite só estará concluído depois que o professor o aceitar.
