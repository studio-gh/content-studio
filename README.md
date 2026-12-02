# Content Studio

Workspace interno para organizar marcas e transformar ideias em conteúdo.

## Módulos
- Central da Marca
- Canto das Ideias
- Biblioteca
- Planejamento de Conteúdo
- Visão geral

## Arquitetura
- Interface: aplicação web única em `index.html`.
- Fonte de dados: Notion.
- Backend: Cloudflare Worker.
- Segredos: somente nos secrets do Worker, nunca no navegador.

## Estado
A interface principal foi consolidada e a antiga prévia do Instagram foi removida. As áreas dependem da disponibilidade dos respectivos endpoints do Worker. Consulte [API.md](./API.md) para ver o estado e as pendências de integração.
