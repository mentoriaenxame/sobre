# CRM System 1.0.1 (Backup Version)

**Esta Ã© uma versÃ£o de backup do CRM System 1.0 antes da implementaÃ§Ã£o do sistema de autenticaÃ§Ã£o.**

Este Ã© um sistema de CRM (Customer Relationship Management) desenvolvido com Next.js 15, React e TypeScript. O sistema inclui funcionalidades para gerenciar clientes, atividades, tarefas, eventos e visualizar mÃ©tricas de negÃ³cios.

## PrÃ©-requisitos

- Node.js (versÃ£o 18 ou superior)
- pnpm (ou npm/yarn)
- Git
- PostgreSQL (para persistÃªncia de dados)

## InstalaÃ§Ã£o

1. Clone este repositÃ³rio:

```bash
git clone <url-do-repositorio>
cd crm-system1.0
```

2. Instale as dependÃªncias:

```bash
pnpm install
# ou
npm install
```

## ConfiguraÃ§Ã£o do banco de dados

Este projeto utiliza PostgreSQL para persistÃªncia de dados. VocÃª pode configurar localmente ou em uma VPS remota.

### ConfiguraÃ§Ã£o local
Siga os passos em `POSTGRES-CONFIG.md` para configurar o banco de dados localmente.

### ConfiguraÃ§Ã£o em VPS remota
Se estiver usando uma VPS com PostgreSQL, atualize as variÃ¡veis de ambiente em `.env.local` com as credenciais da sua VPS:

```env
DB_USER=seu_usuario
DB_HOST=seu_ip_da_vps
DB_NAME=nome_do_banco
DB_PASSWORD=sua_senha_segura
DB_PORT=5432
```

Para criar o banco de dados remotamente, vocÃª pode usar o script `create-db-remote.sql`. Primeiro conecte-se ao PostgreSQL na sua VPS:

```bash
psql -h seu_ip_da_vps -U seu_usuario -p 5432
```

Depois execute os comandos de criaÃ§Ã£o do banco de dados.

## Rodando o servidor local

Para rodar o servidor local em modo de desenvolvimento:

```bash
pnpm dev
# ou
npm run dev
```

O servidor estarÃ¡ disponÃ­vel em [http://localhost:3000](http://localhost:3000)

## Scripts disponÃ­veis

- `pnpm dev` - Inicia o servidor de desenvolvimento
- `pnpm build` - Cria uma build de produÃ§Ã£o
- `pnpm start` - Inicia o servidor em modo produÃ§Ã£o (apÃ³s build)
- `pnpm lint` - Executa a verificaÃ§Ã£o de lint
- `pnpm run db:test` - Testa a conexÃ£o com o banco de dados PostgreSQL (requer que o banco esteja configurado e em execuÃ§Ã£o)

## Estrutura do projeto

- `/app` - Arquivos de pÃ¡ginas e layout do Next.js 15
- `/components` - Componentes reutilizÃ¡veis do sistema
- `/lib` - LÃ³gica de negÃ³cios, contexto e tipos
- `/public` - Arquivos estÃ¡ticos
- `/styles` - Estilos globais e componentes
- `/db-schema.sql` - Script para criaÃ§Ã£o das tabelas do banco de dados
- `/db-seed.sql` - Script para inserÃ§Ã£o de dados iniciais

## Funcionalidades

- Dashboard com mÃ©tricas de negÃ³cios
- GestÃ£o de clientes (CRUD completo)
- Controle de atividades e tarefas
- Sistema de eventos e calendÃ¡rio
- VisualizaÃ§Ãµes de dados (grÃ¡ficos de receita e pipeline)

## Tecnologias utilizadas

- Next.js 15
- React 19
- TypeScript
- Tailwind CSS
- PostgreSQL
- pg (driver PostgreSQL)
- Radix UI
- Shadcn UI
- Recharts (grÃ¡ficos)
- Lucide React (Ã­cones)
- Zod (validaÃ§Ã£o de formulÃ¡rios)
- React Hook Form

## ConfiguraÃ§Ã£o do ambiente

Configure as variÃ¡veis de ambiente no arquivo `.env.local`:

Para conexÃ£o local:
```env
# ConfiguraÃ§Ãµes do Next.js
NEXT_PUBLIC_BASE_URL=http://localhost:3000

# ConfiguraÃ§Ãµes de API
NEXT_PUBLIC_API_URL=http://localhost:3000/api

# ConfiguraÃ§Ãµes do banco de dados PostgreSQL (local)
DB_USER=postgres
DB_HOST=localhost
DB_NAME=crm_db
DB_PASSWORD=sua_senha_local
DB_PORT=5432
```

Para conexÃ£o remota com VPS:
```env
# ConfiguraÃ§Ãµes do Next.js
NEXT_PUBLIC_BASE_URL=http://localhost:3000

# ConfiguraÃ§Ãµes de API
NEXT_PUBLIC_API_URL=http://localhost:3000/api

# ConfiguraÃ§Ãµes do banco de dados PostgreSQL (VPS remota)
DB_USER=postgres
DB_HOST=<SEU_SERVIDOR_IP> # atualize com o IP do seu servidor
DB_NAME=<SEU_BANCO_POSTGRES> # use o nome que voce criou
DB_PASSWORD=<SUA_SENHA_POSTGRES> # informe a senha configurada
DB_PORT=5432
# ConfiguraÃ§Ã£o de SSL para conexÃ£o com VPS (deixar como false para conexÃ£o direta sem SSL)
DB_SSL=false
```

## Banco de dados

O sistema utiliza PostgreSQL como banco de dados. Os principais modelos sÃ£o:

- Clientes
- Atividades
- Tarefas
- Eventos
- UsuÃ¡rios

Consulte `db-schema.sql` para ver a estrutura completa do banco de dados.

### Testando a conexÃ£o com o banco de dados

Para testar se a conexÃ£o com o banco de dados estÃ¡ configurada corretamente, execute:

```bash
pnpm run db:test
```

Este comando tentarÃ¡ se conectar ao banco de dados com as credenciais definidas no arquivo `.env.local`. Certifique-se de que:

1. O PostgreSQL esteja em execuÃ§Ã£o na sua mÃ¡quina
2. O banco de dados especificado em `DB_NAME` tenha sido criado
3. O usuÃ¡rio especificado em `DB_USER` tenha as permissÃµes necessÃ¡rias
4. A senha em `DB_PASSWORD` esteja correta

Se o teste falhar com um erro de conexÃ£o recusada (ECONNREFUSED), isso indica que o PostgreSQL nÃ£o estÃ¡ em execuÃ§Ã£o ou nÃ£o estÃ¡ acessÃ­vel na porta especificada. Se falhar com erro de autenticaÃ§Ã£o, verifique usuÃ¡rio e senha.

## ContribuiÃ§Ã£o

1. FaÃ§a um fork do projeto
2. Crie uma branch para sua feature: `git checkout -b minha-feature`
3. FaÃ§a commit de suas alteraÃ§Ãµes: `git commit -m 'Adiciona nova feature'`
4. FaÃ§a push para a branch: `git push origin minha-feature`
5. Abra um Pull Request
