# API de Gestão de Manutenção Predial

Backend NestJS e PostgreSQL para atendimento de chamados, gestão de condomínios, despesas, relatórios e OCR. É uma entrega coletiva do Projeto de Desenvolvimento Web do IFPE. Este guia de portfólio, revisado com assistência de IA, fica fora do diretório executável para documentar a API sem alterar os arquivos de implantação.

[Portfólio do projeto](../../README.md) · [Arquitetura](../../docs/arquitetura/README.md) · [Rotas HTTP](../../README.md#principais-rotas-da-api) · [Modelo de dados](../../db/modelo-de-dados.md) · [QA](../../qa/README.md)

## Organização dos módulos

| Domínio | Responsabilidade | Código |
| --- | --- | --- |
| Autenticação | Sessão, login e acesso ao perfil | [auth](../../backend/src/auth/) |
| Condomínios e usuários | Vínculos, gestores, solicitações e perfis | [condominios](../../backend/src/condominios/) · [usuarios](../../backend/src/usuarios/) |
| Chamados | Registro, triagem, atribuição e evolução | [chamados](../../backend/src/chamados/) |
| Financeiro | Despesas, anexos e fila de OCR | [financeiro](../../backend/src/financeiro/) |
| Relatórios | Consulta e consolidação de despesas | [relatorios](../../backend/src/relatorios/) |
| Saúde | Rota de diagnóstico da API | [health](../../backend/src/health/) |

No modo local, o domínio Financeiro pode executar em um processo separado, com chamadas HTTP internas. A persistência permanece compartilhada. Consulte a arquitetura para os limites dessa separação.

## Contrato HTTP e autenticação

Rotas públicas da API usam o prefixo /api. O login cria uma sessão; clientes devem preservar o cookie HttpOnly retornado em Set-Cookie e enviá-lo nas chamadas autenticadas. O backend valida o perfil e o acesso aos recursos. A lista completa de rotas e permissões está no [README principal](../../README.md#principais-rotas-da-api).

O [controlador de Chamados](../../backend/src/chamados/chamados.controller.ts) aceita abertura por condômino, síndico e administrador, sujeita às regras do serviço. As verificações ficam nos [testes de abertura](../../qa/backend/e2e/chamados/abertura.e2e-spec.ts).

## Preparar e executar

O pipeline usa Node.js 24. A opção recomendada de execução completa está no [guia Docker Compose](../../README.md#com-docker-compose). Para desenvolvimento da API sem Docker:

1. Copie .env.example para .env e configure DATABASE_URL ou DB_*.
2. Provisione o PostgreSQL com os [scripts do projeto](../../db/README.md). No PowerShell, a partir de backend, o script documentado é ..\db\scripts\iniciar-banco.ps1.
3. Instale dependências e inicie a API.

~~~bash
npm ci
npm run start:dev
~~~

Para build e execução de produção local:

~~~bash
npm run build
npm run start:prod
~~~

O schema SQL de db/ é fonte da verdade; a sincronização automática do TypeORM permanece desabilitada. Na nuvem, siga a [ordem de implantação do banco](../../db/DEPLOY_NUVEM_SUPABASE.md), com a conexão e TLS exigidos pelo provedor. Nunca versione credenciais.

## Validação

A partir de backend:

~~~bash
npm test
npm run test:e2e
npm run test:cov
npm run build
~~~

As configurações e testes ficam em [qa/backend](../../qa/backend/); veja o [guia de QA](../../qa/README.md) para preparação dos ambientes e testes PostgreSQL. O [workflow de CI](../../.github/workflows/ci.yml) executa lint, testes e builds; não confunda essas verificações com a validação de todos os serviços externos.

## Operação e observabilidade

- Rota /api/health: diagnóstico de prontidão da API e banco.
- X-Request-ID e logs HTTP: correlação de requisições.
- Eventos OCR associados ao trabalhoId: acompanhamento da reserva e finalização do processamento.
- Worker PaddleOCR e serviço de criticidade são executados separadamente.

Consulte o [manual operacional](../../docs/arquitetura/OPERACAO.md) para reprodução e diagnóstico. Esses sinais são os descritos no projeto; não implicam instrumentação automática por ferramentas comerciais ou garantias de SLA.

## Deploy da demo

No ambiente documentado, API e frontend no Render acompanham a main e aguardam a aprovação das verificações do GitHub Actions para publicar alterações das respectivas pastas. O serviço Python de criticidade tem publicação manual. Confira migrações e versões publicadas antes de validar o endpoint [saúde da API](https://projeto-desenvolvimento-web-33on.onrender.com/api/health).

Se o CI passar e nenhum deploy aparecer, confira os eventos do Render, a revisão efetivamente publicada e o acesso do aplicativo Render ao repositório. Não faça deploy apenas para validar a documentação.

## Créditos

O NestJS é o framework utilizado. Os autores do sistema e suas respectivas contribuições estão nos [créditos do projeto](../../README.md#colaboradores).
