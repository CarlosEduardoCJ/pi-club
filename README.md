# Pi Club

Rede social de clubes escolares do Piauí. Cada escola tem seus clubes, como jogos ou programação, e um feed só de texto, no estilo do antigo Twitter.

Exemplo: o CETI Liceu Paranaibano tem um clube de jogos ou programação no app.

## Tecnologias

- React + Vite + TypeScript
- Tailwind CSS e componentes shadcn/ui (Radix)
- Supabase (banco de dados e autenticação)
- Drizzle ORM e TanStack Query
- Testes: Vitest e Playwright

## Como rodar

Você precisa do Node.js instalado.

```sh
# 1. Instalar as dependências
npm install

# 2. Criar o arquivo de variáveis de ambiente
cp .env.example .env.local
#    e preencher VITE_SUPABASE_URL, VITE_SUPABASE_PUBLISHABLE_KEY e VITE_SUPABASE_PROJECT_ID
#    (valores em Supabase → Project Settings → API)

# 3. Rodar o site em modo de desenvolvimento
npm run dev
```

O `.env` e o `.env.local` não vão para o GitHub.

## Scripts

- `npm run dev`: roda o site localmente
- `npm run build`: gera a versão de produção
- `npm run test`: roda os testes
- `npm run lint`: confere o estilo do código
