# AtendePro — Guia de Deploy em Produção

> Versão 2.4.0 · React + TypeScript + Vite + Supabase + Vercel

---

## Pré-requisitos

| Ferramenta | Versão mínima | Link |
|---|---|---|
| Node.js | 18.x | https://nodejs.org |
| npm | 9.x | incluso com Node |
| Conta Supabase | gratuita | https://supabase.com |
| Conta Vercel | gratuita | https://vercel.com |
| Git | qualquer | https://git-scm.com |

---

## 1. Configurar Supabase

### 1.1 Criar projeto

1. Acesse https://supabase.com/dashboard
2. Clique em **New project**
3. Preencha:
   - **Name**: `atendepro-producao`
   - **Database password**: anote em local seguro
   - **Region**: `South America (São Paulo)` — `sa-east-1`
4. Aguarde o projeto inicializar (~2 min)

### 1.2 Executar migrations

No painel do Supabase, acesse **SQL Editor** e execute os arquivos **nesta ordem**:

```
supabase/migrations/001_schema.sql   ← tabelas, índices, views, funções
supabase/migrations/002_rls.sql      ← Row Level Security e permissões
supabase/migrations/003_seed.sql     ← OPCIONAL: dados de demonstração
```

**Como executar:**
1. Abra o arquivo no editor de texto
2. Copie todo o conteúdo
3. Cole no **SQL Editor** do Supabase
4. Clique em **RUN**
5. Verifique que não há erros no painel inferior

### 1.3 Habilitar Realtime

1. No painel Supabase: **Database → Replication**
2. Clique em `supabase_realtime`
3. Habilite as tabelas:
   - ✅ `senhas`
   - ✅ `chamadas`
4. Salve

### 1.4 Obter credenciais

1. Acesse **Settings → API**
2. Anote:
   - **Project URL**: `https://xxxxxxxxxxxx.supabase.co`
   - **anon public key**: `eyJhbGci...` (chave longa)

---

## 2. Configurar variáveis de ambiente

### 2.1 Para desenvolvimento local

```bash
# Copie o arquivo de exemplo
cp .env.example .env.local

# Edite com suas credenciais reais
nano .env.local   # ou use VS Code: code .env.local
```

Preencha obrigatoriamente:
```env
VITE_SUPABASE_URL=https://SEU_PROJETO.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
VITE_INSTITUTION_NAME=Nome do Seu Cartório
VITE_INSTITUTION_SHORT=CARTÓRIO
```

### 2.2 Para produção na Vercel

Configure via painel ou CLI (veja seção 4).

---

## 3. Instalar e testar localmente

```bash
# Instalar dependências
npm install

# Verificar tipos TypeScript (zero erros esperado)
npm run type-check

# Iniciar servidor de desenvolvimento
npm run dev
# → http://localhost:3000

# Testar build de produção localmente
npm run build
npm run preview
# → http://localhost:4173
```

### URLs locais

| Tela | URL |
|---|---|
| Emissão de Senhas (touchscreen) | http://localhost:3000/ |
| Painel TV (fullscreen) | http://localhost:3000/painel-tv |
| Painel Atendente | http://localhost:3000/atendente |
| Dashboard | http://localhost:3000/dashboard |
| Relatórios | http://localhost:3000/relatorios |

---

## 4. Deploy na Vercel

### Opção A — Via GitHub (recomendado)

```bash
# 1. Inicializar repositório Git
git init
git add .
git commit -m "feat: AtendePro v2.4.0 inicial"

# 2. Criar repositório no GitHub
# → https://github.com/new → nome: atendepro

# 3. Conectar e enviar
git remote add origin https://github.com/SEU_USUARIO/atendepro.git
git branch -M main
git push -u origin main
```

4. No painel Vercel:
   - Clique **Add New Project**
   - Importe o repositório `atendepro`
   - Framework: **Vite** (detectado automaticamente)
   - Build Command: `npm run build:ci`
   - Output Directory: `dist`

5. Configure as variáveis de ambiente em **Settings → Environment Variables**:

```
VITE_SUPABASE_URL          = https://xxxx.supabase.co
VITE_SUPABASE_ANON_KEY     = eyJ...
VITE_INSTITUTION_NAME      = Cartório de Registro de Imóveis
VITE_INSTITUTION_SHORT     = CARTÓRIO
VITE_PRIORITY_RATIO        = 2
VITE_GUICHES               = 01,02,03,04,05
VITE_ALERT_YELLOW_MIN      = 20
VITE_ALERT_RED_MIN         = 30
VITE_VOICE_RATE            = 0.9
VITE_VOICE_VOLUME          = 0.9
VITE_VOICE_REPEAT          = false
VITE_APP_ENV               = production
VITE_DEBUG                 = false
```

6. Clique **Deploy** → aguarde ~1 min → ✅ live!

### Opção B — Via Vercel CLI

```bash
# Instalar CLI
npm i -g vercel

# Login
vercel login

# Deploy (primeira vez — interactive)
vercel

# Configurar variáveis de ambiente
vercel env add VITE_SUPABASE_URL
vercel env add VITE_SUPABASE_ANON_KEY
# ... repita para cada variável

# Deploy em produção
vercel --prod
```

---

## 5. Configurar domínio personalizado (opcional)

1. Vercel → seu projeto → **Settings → Domains**
2. Adicione: `atendimento.seucarorio.com.br`
3. No painel DNS do seu domínio, adicione registro CNAME:
   ```
   atendimento  CNAME  cname.vercel-dns.com
   ```
4. Aguarde propagação (até 24h)

---

## 6. Estrutura de URLs em produção

Configure telas em diferentes dispositivos:

| Dispositivo | URL | Observação |
|---|---|---|
| Totem de senhas | `/` | Modo kiosk, touchscreen |
| TV da sala | `/painel-tv` | Abrir em fullscreen (F11) |
| PC do atendente G01 | `/atendente` | Selecionar guichê 01 |
| PC do atendente G02 | `/atendente` | Selecionar guichê 02 |
| Gerência | `/dashboard` | Visão geral |
| Relatórios | `/relatorios` | Exportação de dados |

**Dica para TV:** abrir `https://seusite.vercel.app/painel-tv` e pressionar F11

---

## 7. Atualizações futuras

```bash
# Após modificar o código
git add .
git commit -m "feat: descrição da mudança"
git push origin main
# Vercel faz deploy automático ✅
```

Para migrations novas:
1. Crie `supabase/migrations/004_nova_feature.sql`
2. Execute manualmente no SQL Editor do Supabase
3. Commit o arquivo no git (versionamento)

---

## 8. Monitoramento

- **Logs em tempo real**: Vercel → seu projeto → **Functions** → **Logs**
- **Queries lentas**: Supabase → **Database → Performance**
- **Erros de Realtime**: Supabase → **Database → Replication**
- **Uso de banda**: Supabase → **Settings → Usage**

---

## 9. Limites do plano gratuito

| Serviço | Limite Free | Quando fazer upgrade |
|---|---|---|
| Vercel | 100 GB bandwidth/mês | > 50 usuários simultâneos |
| Supabase DB | 500 MB | > 6 meses de dados |
| Supabase Realtime | 200 conexões | > 50 guichês simultâneos |
| Supabase API | 50.000 req/mês | Alto volume diário |

Para um cartório típico (< 200 senhas/dia), o plano gratuito dos dois serviços é suficiente por anos.

---

## 10. Checklist pré-lançamento

- [ ] Migrations 001 e 002 executadas sem erros
- [ ] Realtime habilitado para `senhas` e `chamadas`
- [ ] `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY` configurados na Vercel
- [ ] `VITE_INSTITUTION_NAME` com o nome real do estabelecimento
- [ ] Build sem erros TypeScript (`npm run type-check`)
- [ ] Testado emissão de senha → aparece no Painel TV
- [ ] Testado chamada no Painel Atendente → voz fala em PT-BR
- [ ] Testado atualização entre dois navegadores (realtime)
- [ ] URL da Vercel acessível de todos os dispositivos da rede

---

## Suporte

Dúvidas sobre Supabase: https://supabase.com/docs  
Dúvidas sobre Vercel: https://vercel.com/docs  
Documentação Vite: https://vitejs.dev
