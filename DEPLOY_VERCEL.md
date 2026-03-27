# Guia Completo de Deploy na Vercel

## 🔧 Problema Resolvido

O erro **404** que você recebeu foi causado pela configuração incorreta do projeto. O projeto estava tentando usar um servidor Express tradicional, mas deveria ser um projeto Vite puro (frontend-only).

**O que foi corrigido:**
- ✅ Removido `server/index.ts` do build
- ✅ Configurado `vercel.json` para Vite
- ✅ Atualizado `package.json` com scripts corretos
- ✅ Otimizado `vite.config.ts` para Vercel

## 🚀 Passo a Passo para Deploy

### Passo 1: Preparar o Repositório GitHub

```bash
# 1. Clonar ou criar novo repositório
git clone <seu-repositorio> cloaker-advanced
cd cloaker-advanced

# 2. Adicionar todos os arquivos
git add .

# 3. Fazer commit inicial
git commit -m "feat: Advanced Cloaker com Dashboard completo"

# 4. Fazer push para GitHub
git push -u origin main
```

### Passo 2: Conectar ao Vercel

#### Opção A: Via Dashboard Vercel (Recomendado)

1. Acesse [vercel.com](https://vercel.com)
2. Clique em **"New Project"**
3. Selecione **"Import Git Repository"**
4. Conecte sua conta GitHub
5. Selecione o repositório `cloaker-advanced`
6. Configure as variáveis de ambiente (se necessário)
7. Clique em **"Deploy"**

#### Opção B: Via CLI Vercel

```bash
# 1. Instalar Vercel CLI
npm i -g vercel

# 2. Fazer login
vercel login

# 3. Deploy
vercel

# 4. Deploy em produção
vercel --prod
```

### Passo 3: Configuração Automática

A Vercel detectará automaticamente:
- ✅ Framework: Vite
- ✅ Build Command: `pnpm build`
- ✅ Output Directory: `dist/public`
- ✅ Install Command: `pnpm install`

**Não é necessário fazer nada manual!**

## 📋 Estrutura de Arquivos Importante

```
cloaker-advanced/
├── vercel.json              ← Configuração Vercel
├── vite.config.ts           ← Configuração Vite (ATUALIZADO)
├── package.json             ← Scripts corretos (ATUALIZADO)
├── middleware.ts            ← Edge Middleware
├── client/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Home.tsx
│   │   │   ├── Black.tsx
│   │   │   ├── White.tsx
│   │   │   ├── Dashboard/
│   │   │   │   ├── Login.tsx
│   │   │   │   ├── Index.tsx
│   │   │   │   ├── LinkManager.tsx
│   │   │   │   └── TrafficMonitor.tsx
│   │   │   └── api/
│   │   │       ├── traffic-info.ts
│   │   │       └── health.ts
│   │   ├── App.tsx
│   │   └── index.css
│   └── index.html
└── README.md
```

## ✅ Verificação Pós-Deploy

Após o deploy, teste:

1. **Home Page**: `https://seu-dominio.vercel.app/`
   - Deve exibir a página inicial com links

2. **Página Black**: `https://seu-dominio.vercel.app/black`
   - Deve exibir conteúdo premium

3. **Página White**: `https://seu-dominio.vercel.app/white`
   - Deve exibir conteúdo geral

4. **Dashboard Login**: `https://seu-dominio.vercel.app/dashboard/login`
   - Deve exibir formulário de login
   - Senha: `admin123`

5. **Dashboard**: `https://seu-dominio.vercel.app/dashboard`
   - Deve exibir painel com abas

6. **API Health**: `https://seu-dominio.vercel.app/api/health`
   - Deve retornar JSON com status

7. **API Traffic**: `https://seu-dominio.vercel.app/api/traffic-info`
   - Deve retornar informações de tráfego

## 🔒 Variáveis de Ambiente

Se precisar adicionar variáveis de ambiente:

1. Vá para **Settings** → **Environment Variables**
2. Adicione as variáveis necessárias
3. Clique em **"Save"**
4. Redeploy (automático)

## 🌐 Domínio Customizado

Para usar seu próprio domínio:

1. Vá para **Settings** → **Domains**
2. Clique em **"Add Domain"**
3. Digite seu domínio
4. Siga as instruções de DNS
5. Aguarde propagação (até 48 horas)

## 📊 Monitoramento

Após deploy, monitore:

1. **Analytics**: Dashboard Vercel mostra tráfego
2. **Logs**: Clique em **"Deployments"** → **"View Logs"**
3. **Performance**: Vercel fornece métricas automáticas

## 🐛 Troubleshooting

### Erro: "Failed to load resource: 404"

**Causa**: Arquivo não encontrado ou rota incorreta

**Solução**:
```bash
# 1. Verificar build local
pnpm build

# 2. Verificar se dist/public foi criado
ls -la dist/public/

# 3. Fazer rebuild na Vercel
# Vá para Deployments → Redeploy
```

### Erro: "Cannot find module"

**Causa**: Dependências não instaladas

**Solução**:
```bash
# 1. Limpar node_modules
rm -rf node_modules pnpm-lock.yaml

# 2. Reinstalar
pnpm install

# 3. Fazer push
git push
```

### Dashboard não carrega

**Causa**: Middleware não está funcionando

**Solução**:
1. Verificar se `middleware.ts` está na raiz
2. Verificar se rotas estão corretas em `App.tsx`
3. Limpar cache do navegador (Ctrl+Shift+Del)

### Página em branco

**Causa**: Build falhou ou arquivo não encontrado

**Solução**:
1. Verificar logs da Vercel
2. Executar `pnpm build` localmente
3. Verificar console do navegador (F12)

## 📝 Scripts Disponíveis

```bash
# Desenvolvimento local
pnpm dev

# Build para produção
pnpm build

# Preview do build
pnpm preview

# Type check
pnpm check

# Formatar código
pnpm format
```

## 🔄 Atualizações Futuras

Para fazer atualizações:

```bash
# 1. Fazer alterações localmente
# 2. Testar com pnpm dev
# 3. Fazer commit
git add .
git commit -m "fix: descrição da mudança"

# 4. Fazer push
git push

# 5. Vercel fará deploy automático!
```

## 📞 Suporte

Se encontrar problemas:

1. **Verificar logs Vercel**: Dashboard → Deployments → View Logs
2. **Verificar console do navegador**: F12 → Console
3. **Verificar arquivo middleware.ts**: Deve estar na raiz
4. **Testar localmente**: `pnpm dev`

## 🎯 Checklist Final

- [ ] Repositório GitHub criado
- [ ] Vercel conectado ao GitHub
- [ ] Deploy realizado com sucesso
- [ ] Home page carrega
- [ ] Páginas Black/White carregam
- [ ] Dashboard login funciona
- [ ] Middleware está ativo
- [ ] APIs retornam dados

---

**Seu projeto está pronto para produção! 🚀**

Qualquer dúvida, consulte o arquivo `README.md` ou `DASHBOARD_README.md`.
