# SINDESC-PA

Portal institucional dos profissionais de enfermagem e saúde de Castanhal. A interface organiza notícias, documentos coletivos e serviços para a categoria.

![Página pública do portal, apresentada no estudo de caso.](docs/preview.webp)

<sub>Página pública do portal, apresentada no estudo de caso.</sub>

[Abrir site](https://sindesc-pa.vercel.app/) · [Ver estudo de caso](https://www.danielneri.pro/pt/work/sindesc-pa) · [CMS compartilhado](https://github.com/c7bc/sindicato-backend)

## O que revisar

| Área | Código |
| --- | --- |
| Página inicial e notícias | [Home](app/page.tsx) e [publicações](app/publicacoes/) |
| Documentos coletivos | [Acordos](app/acts/page.tsx) e [convenções](app/ccts/page.tsx) |
| Atendimento à categoria | [Serviços](app/servicos/page.tsx) e [contato](app/contato/page.tsx) |
| Cache editorial | [Rota de revalidação](app/api/revalidate/route.ts) |

## Execução local

A aplicação usa Next.js, React, TypeScript e Tailwind CSS. Para visualizar conteúdo editorial local, configure o endereço de uma instância de teste do CMS e, quando necessário, as credenciais documentadas no projeto do CMS.

~~~sh
npm ci
npm run dev
npm run build
~~~

O servidor de desenvolvimento atende em [localhost:3000](http://localhost:3000).

## Direitos

Projeto proprietário de SINDESC-PA — Sindicato dos Profissionais de Enfermagem e Saúde de Castanhal. A disponibilidade do código serve para consulta e preserva os direitos do contratante.
