# AtendePro — Sistema de Chamada de Senhas

Sistema profissional de gerenciamento de filas e chamada de senhas para cartórios, clínicas e repartições públicas.

## Stack

- **React 18** + **TypeScript** (strict)
- **Vite 5** — build ultrarrápido
- **Zustand** — estado global reativo
- **Supabase** — banco de dados PostgreSQL + Realtime via WebSocket
- **Framer Motion** — animações fluidas
- **Recharts** — gráficos do dashboard
- **react-hot-toast** — notificações
- **react-router-dom v6** — roteamento SPA

---

## Pré-requisitos

- Node.js **≥ 18**
- npm **≥ 9**
- Conta no [Supabase](https://supabase.com) (gratuita)
- Conta na [Vercel](https://vercel.com) (gratuita)

---

## Setup Local

### 1. Clone e instale

```bash
git clone https://github.com/seu-usuario/atendepro.git
cd atendepro
npm install
```

### 2. Configure o banco de dados (Supabase)

1. Acesse [supabase.com](https://supabase.com) e crie um novo projeto
2. No menu lateral, vá em **SQL Editor**
3. Copie e execute o conteúdo de `supabase/migrations/001_initial_schema.sql`
4. Vá em **Project Settings → API**
5. Copie a **Project URL** e a chave **anon public**

### 3. Crie o arquivo de ambiente

```bash
cp .env.example .env.local
```

Edite `.env.local` com seus valores:

```env
VITE_SUPABASE_URL=https://xxxxxxxxxxxx.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
VITE_INSTITUTION_NAME=Cartório de Registro de Imóveis
VITE_INSTITUTION_SHORT=CARTÓRIO
```

### 4. Inicie o servidor de desenvolvimento

```bash
npm run dev
```

Acesse: `http://localhost:3000`

---

## Estrutura do Projeto

```
atendepro/
├── public/
│   └── favicon.svg
├── src/
│   ├── assets/          # Imagens e arquivos estáticos
│   ├── components/
│   │   ├── ErrorBoundary.tsx
│   │   ├── Layout.tsx
│   │   └── LoadingScreen.tsx
│   ├── hooks/
│   │   ├── useSom.ts     # Web Audio API
│   │   └── useVoz.ts     # SpeechSynthesis API
│   ├── lib/
│   │   ├── constants.ts  # Tipos de senha, rotas, cores
│   │   ├── env.ts        # Validação das variáveis de ambiente
│   │   └── supabase.ts   # Cliente Supabase tipado
│   ├── pages/
│   │   ├── PageAtendente.tsx
│   │   ├── PageDashboard.tsx
│   │   ├── PageEmissao.tsx
│   │   ├── PagePainelTV.tsx
│   │   └── PageRelatorios.tsx
│   ├── store/
│   │   └── useAtendimentoStore.ts  # Zustand store com Realtime
│   ├── styles/
│   │   └── global.css
│   ├── types/
│   │   └── index.ts
│   ├── App.tsx
│   ├── main.tsx
│   └── vite-env.d.ts
├── supabase/
│   └── migrations/
│       └── 001_initial_schema.sql
├── .env.example
├── .gitignore
├── index.html
├── package.json
├── tsconfig.json
├── tsconfig.node.json
├── vercel.json
└── vite.config.ts
```

---

## Rotas

| Rota           | Descrição                                   | Tela             |
|----------------|---------------------------------------------|------------------|
| `/`            | Emissão de senhas (touchscreen)             | Pública / Totem  |
| `/painel-tv`   | Painel de chamadas fullscreen               | TV / Monitor     |
| `/atendente`   | Painel do guichê (chamar, finalizar)        | Atendente        |
| `/dashboard`   | Métricas e gráficos em tempo real           | Gestão           |
| `/relatorios`  | Relatórios detalhados com exportação CSV    | Gestão           |

---

## Deploy na Vercel

### Opção A — via CLI (recomendado)

```bash
npm install -g vercel
vercel login
vercel --prod
```

Durante o setup, configure as variáveis de ambiente quando solicitado.

### Opção B — via GitHub

1. Faça push do projeto para um repositório GitHub
2. Acesse [vercel.com/new](https://vercel.com/new)
3. Importe o repositório
4. Em **Environment Variables**, adicione todas as variáveis do `.env.example`
5. Clique em **Deploy**

### Variáveis obrigatórias na Vercel

| Variável                  | Onde encontrar                              |
|---------------------------|---------------------------------------------|
| `VITE_SUPABASE_URL`       | Supabase → Project Settings → API           |
| `VITE_SUPABASE_ANON_KEY`  | Supabase → Project Settings → API           |
| `VITE_INSTITUTION_NAME`   | Nome da sua instituição                     |
| `VITE_INSTITUTION_SHORT`  | Sigla curta (ex: CARTÓRIO)                  |

> As demais variáveis têm valores padrão e são opcionais.

---

## Configuração do Realtime (Supabase)

O sistema usa `postgres_changes` do Supabase para sincronizar filas em tempo real.

Para garantir que funcione:

1. No Supabase, vá em **Database → Replication**
2. Confirme que as tabelas `senhas` e `chamadas` estão na publicação `supabase_realtime`
3. O script SQL já executa isso automaticamente, mas verifique se está ativo

---

## Scripts disponíveis

```bash
npm run dev          # Servidor de desenvolvimento
npm run build        # Build de produção (inclui type-check)
npm run build:ci     # Build sem type-check (para CI/CD)
npm run preview      # Prévia do build de produção
npm run type-check   # Verifica TypeScript sem gerar arquivos
npm run lint         # ESLint
npm run lint:fix     # ESLint com autocorreção
```

---

## Personalização

### Trocar nome da instituição
Edite `VITE_INSTITUTION_NAME` e `VITE_INSTITUTION_SHORT` no `.env.local`.

### Adicionar guichês
Edite `VITE_GUICHES=01,02,03,04,05,06` no `.env.local`.  
Adicione também os guichês na tabela `guiches` do banco.

### Ajustar ratio de prioridade
`VITE_PRIORITY_RATIO=2` significa: a cada 2 preferenciais, chama 1 normal.  
Mude para `3` para chamar 3 preferenciais antes de 1 normal.

### Alertas de tempo na fila
- `VITE_ALERT_YELLOW_MIN=20` — alerta amarelo após 20 minutos
- `VITE_ALERT_RED_MIN=30` — alerta vermelho após 30 minutos

---

## Licença

MIT — uso livre para projetos comerciais e institucionais.
