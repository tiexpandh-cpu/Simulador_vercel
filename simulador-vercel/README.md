# Simulador de Viabilidade — Deploy no Vercel

## Opção 1 — Arrastar e soltar (mais fácil, sem conta necessária)

1. Acesse **https://vercel.com/new**
2. Faça login ou crie uma conta gratuita
3. Clique em **"Deploy without a Git repository"** (ou "Add New > Project")
4. Arraste a pasta **`simulador-vercel/`** inteira para a área de upload
5. Clique em **Deploy**
6. Em ~30 segundos você recebe uma URL pública tipo:
   `https://simulador-viabilidade-abc123.vercel.app`

---

## Opção 2 — Via Vercel CLI (terminal)

### Instalar a CLI
```bash
npm install -g vercel
```

### Fazer o deploy
```bash
cd simulador-vercel
vercel
```

Siga as perguntas:
- **Set up and deploy?** → Y
- **Which scope?** → sua conta
- **Link to existing project?** → N
- **Project name?** → simulador-viabilidade (ou o nome que quiser)
- **In which directory is your code?** → ./
- **Override settings?** → N

Pronto! A URL será exibida no terminal.

### Deploy de atualizações futuras
```bash
vercel --prod
```

---

## Opção 3 — Via GitHub (deploy automático)

1. Crie um repositório no GitHub e envie os arquivos:
```bash
git init
git add .
git commit -m "primeiro deploy"
git remote add origin https://github.com/seu-usuario/simulador-viabilidade.git
git push -u origin main
```

2. Acesse https://vercel.com/new
3. Importe o repositório do GitHub
4. Clique em **Deploy**

A partir daí, **todo `git push` faz deploy automático**.

---

## Estrutura do projeto

```
simulador-vercel/
├── index.html    ← app completo
└── vercel.json   ← configurações de rota e cache
```

---

## Domínio customizado (opcional)

No painel do Vercel:
1. Vá em **Settings > Domains**
2. Adicione seu domínio (ex: `simulador.suaempresa.com.br`)
3. Aponte o DNS conforme as instruções — leva ~5 minutos

---

Documentação oficial: https://vercel.com/docs
