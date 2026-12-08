# PI Club

O PI Club é uma rede social escolar feita para estudantes do Piauí.

Faz parte do programa PIBIC Jr, do Governo do Estado do Piauí em parceria com a FAPEPI, e foi desenvolvido por alunos do CETI Manoel Ricardo, em Parnaíba.

## O que é

A ideia é reunir alunos de diferentes escolas estaduais em clubes, como robótica, xadrez, leitura, programação e teatro.

Dentro do app, o aluno pode publicar no feed da escola ou do clube, seguir colegas, participar de eventos e competições, e conversar em chats de clube e mensagens diretas.

## Acesso

Só entram pessoas com e-mail institucional: `@aluno.edu.pi.gov.br` para alunos e `@professor.edu.pi.gov.br` para professores.

Hoje o app está cadastrado com 341 escolas, todos os CETIs do estado.

## Privacidade

Não há upload de fotos: cada usuário escolhe um dos 43 avatares, por causa das regras de proteção de dados de menores.

## Equipe

- Carlos Eduardo — infraestrutura e banco de dados
- Ana Júlia — compliance e relatórios
- Kennedy — análise de dados e testes de qualidade
- Pedro Henrique — design e comunicação
- Julia — co-apresentadora

A orientação atual é da professora Luciana, desde agosto de 2026.

## Tecnologias

Front-end em React com Tailwind, back-end em Supabase, com banco de dados, autenticação e políticas de acesso por linha. As duas partes são geridas pela plataforma Lovable. O código fica no GitHub.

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
