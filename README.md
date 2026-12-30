
# Leituração

Plataforma web de leitura com acervo organizado por categorias, leitor integrado e gamificação para incentivar o hábito de ler.

## Funcionalidades

- Cadastro, login e perfil de usuário
- Acervo por categoria: educação, literatura, ciência, história, sociais, arte, religião e filosofia
- Leitor de PDF e EPUB no navegador
- Registro de leitura e acompanhamento do progresso
- Metas, ranking, quiz e sugestões de leitura
- Painel administrativo do catálogo

## Tecnologias

- **Front-end:** React, Vite, React Router, Tailwind CSS
- **Back-end:** Supabase (autenticação, PostgreSQL e Edge Functions)

## Como rodar

Você precisa do Node.js e de um projeto no [Supabase](https://supabase.com).

```bash
git clone https://github.com/samuel-lima17/extensao.git
cd extensao/leituracao_supabase
npm install
```

Crie um arquivo `.env.local` nessa pasta com os dados do seu projeto Supabase:

```env
VITE_SUPABASE_URL=sua_url
VITE_SUPABASE_ANON_KEY=sua_chave_anon
```

Aplique no banco os arquivos de `supabase/migrations`, em ordem, e inicie:

```bash
npm run dev
```

O site abre em `http://localhost:3000`.

## Estrutura

```text
leituracao_supabase/
  src/pages/             telas
  src/components/        componentes reutilizáveis
  src/services/          regras de negócio e acesso ao Supabase
  supabase/migrations/   estrutura e dados iniciais do banco
  manual/                guias do projeto
```

## Equipe

Projeto desenvolvido em equipe. Veja os [contribuidores](https://github.com/samuel-lima17/extensao/graphs/contributors).
