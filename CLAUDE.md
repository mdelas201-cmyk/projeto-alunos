# SGAC — Notas de desenvolvimento (análise do projeto)

Sistema de Gerenciamento de Alunos Cotistas. Repositório: `Projeto_alunos` (zip `Projeto_alunos-main`, ~1,4 MB, ~17 mil linhas de código).
Idioma do código, comentários, UI e docs: **português (BR)**. Respostas e commits devem seguir isso.

## Stack
- **Web** (`apps/web`): React 19 + TypeScript 6 + Vite 8, `jspdf` (PDF), `lucide-react` (ícones), lint com `oxlint`. Sem router: navegação por `window.location.hash` (`PageKey` em `types.ts`). Sem lib de gráficos: gráficos em SVG próprio (`StatisticsChart.tsx`).
- **API** (`apps/api`): Node + Express 4 (CommonJS), `express-session` com store próprio em Postgres (`lib/sessionStore.js`, tabela `sessoes`), `bcryptjs`, `multer` (CSV e foto), `csv-parse`, `sqlite3`.
- **Banco**: Postgres do Supabase via `pg` (`DATABASE_URL`). `lib/database.js` mantém `runSql/getSql/allSql` e traduz o SQL de SQLite (`?`→`$n`, AUTOINCREMENT, REAL, BLOB, PRAGMA, `lastID`/`changes`, erro de constraint → `SQLITE_CONSTRAINT`). Pool com 1 conexão. `.env` é carregado automaticamente; RLS ativado nas tabelas; backup = cópia para o esquema `backup`.
- **Um único `package.json` na raiz** serve à API (não existe `apps/api/package.json`); o web tem o seu em `apps/web`.
- Node: `.nvmrc` = 22.12.0; engines `^20.19.0 || >=22.12.0`.
- Testes: `node --test` (runner nativo), 13 arquivos em `apps/api/test/`. Não há testes do front.
- CI (`.github/workflows/ci.yml`): `npm ci`, `npm ci --prefix apps/web`, `npm test`, `npm run lint`, `npm run build`.
- Deploy Vercel: `vercel.json` + `api/index.js`; use a connection string *Transaction pooler* (6543) em `DATABASE_URL`. Dados persistem no Supabase. Local (VS Code): `.env` a partir de `.env.example`.

## Comandos
```
npm install && npm --prefix apps/web install
INITIAL_ADMIN_USERNAME=... INITIAL_ADMIN_PASSWORD=... INITIAL_ADMIN_NAME=... npm run create:admin
npm run quickstart        # build do web + sobe Express + abre navegador
npm run dev               # API com --watch (porta 3000, cai para 3001... se ocupada)
npm run client:dev        # Vite; proxy /api -> localhost:3000
npm test | npm run lint | npm run build
```
Env: `DATABASE_URL`, `PORT`, `NODE_ENV`, `SESSION_SECRET` (obrigatória em produção; em dev usa fallback com aviso), `INITIAL_ADMIN_*`, `LOCAL_AI_MODEL`, `LOCAL_AI_URL` (Ollama, só loopback).

## Estrutura
```
api/index.js                      handler Vercel
apps/api/src/server.js            Express, sessão (cookie gestao.sid, 1h, httpOnly, lax, secure em prod), checagem de Origin em métodos não-GET, serve apps/web/dist
apps/api/src/routes/              auth.js, api.js (1353 linhas: alunos, períodos, estatísticas, usuários, backup, CSV), academicLife.js, research.js
apps/api/src/lib/                 database.js (1769 linhas: schema + queries), auth.js, permissions.js, constants.js, sessionStore.js, helpers.js (ensureAuth), apiResponse.js, utils.js, profilePhoto.js
apps/api/src/modules/students/    controller/service/dto (listagem paginada)
apps/api/src/modules/ai/          chatController, chatDto, commandController (557), aiService (Ollama opcional), knowledgeBase
apps/api/src/modules/academic-life/ academicLife.service.js (1342) + academicLifeSchema.js
apps/api/src/modules/research/    researchSchema.js (tabelas PIPAD)
apps/api/src/scripts/             create-admin.js, quickstart.js
apps/web/src/pages/               Dashboard, Statistics, Registration, Subjects, AcademicLife, Research, Periods, Settings, Permissions
apps/web/src/features/            academics/ (AcademicLifePage, ManagementPanel, RecordMaintenance, api types), chat/ (ChatDrawer), students/student.dto.ts
apps/web/src/components/          AppShell, LoginPage, InitialPasswordPage, StudentForm/Table/Editor/BulletinTable, StatisticsChart, ProfessorSubjectEditor, ProfileAvatar...
apps/web/src/utils/api.ts         cliente HTTP; statisticsPdf.ts, studentBulletinPdf.ts, researchReport.ts, academicDataSource.ts
```
Há docs extensas: `README.md` (arquitetura, ER, casos de uso, permissões), `CONTRIBUTING.md`, `ACCESSIBILITY.md`, `QUICKSTART.md`.

## Perfis e permissões (regra real está na API: `lib/permissions.js` + rotas)
Perfis: **Aluno, Professor, Coordenador, Diretor, Admin** (`manageRoles` = Professor, Coordenador, Diretor, Admin).
- Aluno: só a própria matrícula (vinda da sessão); boletim PDF; requerimentos/documentos próprios.
- Professor: alunos com mesmo curso + turma + disciplina atribuída; edita só a própria matéria (`PATCH /alunos/:m/materias/:subject`); lança no diário somente se `professor_usuario_id` for ele. A API remove das respostas os campos das outras matérias.
- Coordenador: edita alunos do próprio curso; cria calendário/diário/matrícula; **não** cadastra, exclui, CSV, usuários, backup.
- Diretor: igual ao coordenador + cadastra/move/exclui aluno do curso.
- Admin: tudo (CSV, usuários, backup, snapshots de período, módulo de pesquisa PIPAD).
- `canRegisterStudents`/`canDeleteStudents`: Admin e Diretor. `canExportCsv`: só Admin.
- Escopo comparado por texto (curso/turma, case-insensitive, trim).
- Interface esconde opções via `user.capabilities`, mas **a proteção é no servidor**; nunca confiar em curso/matrícula/papel enviados pelo navegador.

## Banco de dados
Tabelas legadas: `alunos` (PK `matricula`; matérias em `materias_json` + colunas `materia1..7`; `nota_final`, `taxa_faltas`, `total_aulas`...), `usuarios` (role, matricula, curso, disciplina, turma, `session_version`, `must_change_password`, foto BLOB), `movimentacoes` (auditoria), `sessoes`, `historico_academico` (snapshot por matrícula+período 0–5, PK composta).
Triggers/índices: trigger apaga conta de Aluno ao excluir aluno; índice único de matrícula normalizada e de conta de aluno por matrícula.
Vida Acadêmica (normalizada, com FKs): `calendarios_academicos`, `eventos_academicos`, `diarios_turma` (índice único de escopo), `matriculas_diario`, `aulas_diario`, `frequencias_aula` (única aula+matrícula), `avaliacoes_diario`, `notas_avaliacao` (única avaliação+matrícula), `requerimentos_academicos` (ABERTO/EM_ANALISE/CONCLUIDO/INDEFERIDO), `documentos_academicos` (só metadados + `referencia_externa`).
Pesquisa PIPAD: `research_profile`, `research_survey`, `research_interviews`, `research_risk_models`, `research_activity`.
Migração: `CREATE TABLE IF NOT EXISTS` + `ensureColumns(...)` (ALTER TABLE ADD COLUMN). Mudanças de schema precisam ser aditivas e coordenadas com DTO/tipos do web.
**Duas camadas coexistem de propósito**: lançar aula/nota no diário NÃO atualiza `materias_json`/nota consolidada. Integrar só de forma explícita e testada.

## Regras de negócio importantes
- Períodos: Bimestre 1–4, Semestre 1–2. Fonte de dados: "atual" ou "snapshot" (snapshot só Admin; sobrescrever exige confirmação).
- Matérias fixas `Matéria 1..7` (constants). Nota < 70 = risco; faltas ≥ 25% = risco (legado). Diário: alerta ≥ 20% faltas, risco ≥ 25%; resumo indisponível se faltam presenças em alguma aula.
- Vermelho na UI = somente risco; alerta não é risco.
- Cadastro de aluno gera senha temporária aleatória, exibida uma vez; `must_change_password` força troca no 1º acesso. Senha: 8–72 bytes (bcrypt).
- Diário: não muda escopo se já tem matrícula/aula/avaliação; fechado não aceita lançamentos; professor responsável deve ser compatível com curso/turma/disciplina.
- Foto: JPEG/PNG/WebP, ≤ 2 MB, rota autenticada, cache privado.
- Resposta da API: `{ success, data | error:{code,message} }` via `lib/apiResponse.js`.
- Assistente: intents fechadas, somente leitura, whitelist de campos, sem acesso direto ao banco; Ollama opcional apenas reformula texto. Mutação → recusa (`mutation_not_allowed`).

## Rotas (resumo)
- `/api/auth`: login, me, logout, password, profile/photo (GET/PUT/DELETE)
- `/api`: periodos, estatisticas, periodos/:p/historico, alunos (CRUD, importar CSV, modelo.csv, `/:m/edicao`, credenciais/redefinir, movimentacao, materias/:subject), turma-materias, materia/:index, usuarios (CRUD), backup, chat
- `/api/vida-academica`: calendarios, eventos, diarios (+matriculas), professores, aulas (+frequencias), avaliacoes (+notas), requerimentos, documentos
- `/api/pesquisa` (Admin): resumo, relatorio, perfis/importar, surveys, entrevistas, modelos, exportacao

## Convenções de contribuição
Gitflow enxuto: `main` (estável), `develop`, `feature/*`, `release/*`, `hotfix/*`. Commits `tipo: resumo` (feat/fix...). PR descreve problema, solução, contratos alterados, testes. Antes do PR: `npm test`, `npm run lint`, `npm run build`. Mudou comportamento → atualizar README no mesmo PR. Acessibilidade: meta WCAG 2.2 AA (teclado, foco em diálogos, alternativa textual para gráficos, contraste/texto/movimento nas Configurações).
Cabeçalhos de arquivo têm comentário "Papel de `x`" — manter o padrão em arquivos novos.

## Pontos de atenção observados (não corrigidos)
1. `SESSION_SECRET` tem fallback fixo fora de produção — ok em dev, nunca usar em deploy sem `NODE_ENV=production`.
2. Checagem de origem só age quando o header `Origin` existe; cookie é SameSite=Lax.
3. Os testes em `apps/api/test/` ainda são da era SQLite (`DATABASE_PATH`, `sqlite3`): precisam ser portados para Postgres antes de `npm test` voltar a passar.
4. `routes/research.js` registra "Geração de relatório Word" mas o endpoint devolve JSON (o relatório é montado no front em `researchReport.ts`) — nomenclatura inconsistente.
5. `routes/api.js` (1353 linhas), `database.js` (1769) e `academicLife.service.js` (1342) são grandes; candidatos a divisão por módulo, mas mudanças são transversais (coordenar com testes).
6. Sem testes automatizados do front; cobertura de API é forte (permissões, risco, diário, migração, foto, IA, pesquisa).
7. Dependências muito recentes (TypeScript 6, Vite 8, React 19.2): conferir compatibilidade ao instalar.
8. Não há integração com SUAP; é apenas "inspirado" nele.

## Status da análise
Leitura de README/QUICKSTART/CONTRIBUTING/ACCESSIBILITY, manifests, `server.js`, rotas, permissões, constantes, schema do banco, módulo de pesquisa, controlador do assistente e tipos do web. Os testes **não foram executados** (instalação de dependências bloqueada neste ambiente). Arquivos grandes (`api.js`, `database.js`, `academicLife.service.js`, páginas do web) foram mapeados pela estrutura, não lidos linha a linha — ler o trecho relevante antes de alterar.
