# Painel de Hábitos

Painel diário de hábitos com mecânicas de jogo (XP, níveis, sequências) para reforçar constância — pensado para funcionar bem com TDAH, priorizando feedback visual imediato a cada hábito marcado.

**[Ver demo ao vivo](#)** — *substitua pelo link do GitHub Pages depois de publicar*

## Funcionalidades

- Grade semanal com checkboxes para cada hábito, incluindo os dias em que cada um se aplica
- Efeito visual de recompensa (cor + animação) ao marcar um hábito
- Contador de sequência ("streak") por hábito e uma sequência geral de "dias perfeitos"
- Sistema de XP e nível que sobe conforme os hábitos são cumpridos
- Relatório mensal exportável (impressão/PDF e CSV) com dias cumpridos, % de constância e maior sequência por hábito
- Login por e-mail (link mágico) com dados sincronizados entre dispositivos

## Stack

- HTML/CSS/JS puro no front-end — sem frameworks, sem build step
- [Supabase](https://supabase.com) como backend: Postgres com Row Level Security para os dados, Auth para login por link mágico
- Hospedado como site estático no GitHub Pages

## Rodando localmente

Basta abrir o `index.html` em um navegador — não há passo de build. A conexão com o Supabase já está configurada no próprio arquivo (chave pública, segura para uso no navegador graças ao RLS).
