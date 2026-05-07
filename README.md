# Rinomaq Entregas

Sistema web pronto para publicar no Vercel.

## Logins

### Administrador
- Usuário: `admin`
- Senha: `919293`

### Motoristas
- Usuário: `breno`
- Senha: `919293`
- Usuário: `kleifor`
- Senha: `919293`

## Como rodar localmente

```bash
npm install
npm run dev
```

## Como publicar no Vercel

1. Crie um repositório no GitHub e envie estes arquivos.
2. Entre no Vercel.
3. Clique em Add New Project.
4. Escolha o repositório.
5. Framework: Vite.
6. Build Command: `npm run build`.
7. Output Directory: `dist`.
8. Clique em Deploy.

## Observação importante

Esta versão salva os dados no navegador usando localStorage. Para vários celulares/computadores compartilharem os mesmos pedidos em tempo real, o próximo passo é ligar em banco de dados, como Supabase/Firebase.
