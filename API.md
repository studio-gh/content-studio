# Content Studio API

API interna do workspace Studio GH / Glermenrik.

Base URL: `https://content-studio-api.studio-gh.workers.dev`

## Áreas da aplicação

- Visão geral
- Central da Marca
- Canto das Ideias
- Biblioteca
- Planejamento de Conteúdo

O Notion permanece como fonte principal dos dados. O navegador conversa somente com o Cloudflare Worker.

## Leitura

- `GET /api/health`: estado do serviço.
- `GET /api/profile?brand=Glermenrik`: perfil da marca selecionada.
- `GET /api/feed?brand=Glermenrik&limit=50`: publicações planejadas da marca, ordenadas por data.
- `GET /api/ideas?brand=Glermenrik`: Canto das Ideias da marca, 50 registros por página.
- `GET /api/assets?brand=Glermenrik`: Biblioteca da marca, 50 registros por página.

Todas as rotas de conteúdo exigem `brand=Glermenrik` ou `brand=Studio%20GH`. Não enviar uma chamada sem marca: a API responde `400`. Ideias e materiais retornam `hasMore` e `nextCursor`; enviar o cursor seguinte como parâmetro `cursor`. Registros antigos que ainda não têm Marca ficam intencionalmente fora das duas visões até serem classificados. Nenhum registro legado foi alterado automaticamente.

## Escrita atualmente disponível no Worker

### `POST /api/ideas`

Cria uma ideia no Notion com status `Nova`.

Campos: `brand` obrigatório (`Glermenrik` ou `Studio GH`), `title` obrigatório (até 180 caracteres), `note` opcional (até 2000), `topic` opcional e `source` opcional (URL http/https). A URL também deve incluir `?brand=`.

**Atenção:** o endpoint ainda usa uma chave de escrita no servidor. Não enviar essa chave pelo HTML ou JavaScript público. A criação pela interface fica desativada até existir autenticação segura para o usuário.

### `POST /api/reorder`

Endpoint legado de ordenação. Não é necessário para o novo planejamento, que usa a propriedade Data.

## Segurança

- `NOTION_TOKEN` e `CONTENT_STUDIO_WRITE_KEY` são secrets do Worker.
- Nunca inserir secrets no repositório ou no navegador.
- A aplicação não deve afirmar que uma área está conectada quando sua chamada falhar.

## Pendências técnicas

- Publicar/verificar a versão atual do Worker.
- Configurar Cloudflare Access para restringir o workspace e o Worker à pessoa autorizada.
- Validar compatibilidade da versão da API do Notion com as três bases.
- Validar a integração real com perfis e registros já classificados por marca. A seleção e o filtro por nome da marca já estão implementados; novos registros devem receber a marca explicitamente.
- Criar endpoints seguros para edição de perfil, publicações, ideias e materiais.
- Configurar autenticação segura antes de habilitar ações de escrita na interface.
- Validar todas as operações no ambiente real.

## Fora do escopo

A antiga prévia visual do perfil do Instagram e a página separada de organização do feed foram retiradas do produto. O foco é o planejamento editorial, não a simulação do Instagram.
