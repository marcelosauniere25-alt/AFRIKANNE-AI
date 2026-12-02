# AFRIKANNE: From Africa to the World

Website da AFRIKANNE, a plataforma que ajuda estudantes africanos a estudar no estrangeiro.

## Estrutura

- `index.html`: o site completo (páginas, ferramentas, PT/EN).
- `supabase/functions/afrikanne-ai/index.ts`: o servidor da AFRIKANNE AI, que liga o site à API do Claude de forma segura.

## Ligar a IA (resumo)

1. Criar um projeto no Supabase.
2. Na Anthropic Console, criar uma chave de API.
3. No Supabase: Edge Functions > Secrets > adicionar `ANTHROPIC_API_KEY` com a chave.
4. Publicar a função `afrikanne-ai`.
5. Em `index.html`, preencher `SUPABASE_URL` e `SUPABASE_ANON_KEY` (Settings > API no Supabase).

Enquanto estes dois valores estiverem vazios, o site funciona em modo demonstração.

A chave da Anthropic nunca deve ser colocada no `index.html`.
