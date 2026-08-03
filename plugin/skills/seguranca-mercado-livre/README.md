# Skill: Segurança Mercado Livre

Uma **skill de Claude Code** que ensina o padrão de segurança da plataforma Mercado Livre
(o que pode / o que não pode) e a postura dos agentes de atendimento. Serve pra quem vai
automatizar uma operação de ML com ajuda de IA e não quer queimar a conta.

## Como instalar (o comprador faz uma vez)

1. Copie a **pasta inteira** `seguranca-mercado-livre/` para a pasta de skills do projeto:
   - **No projeto:** `<seu-projeto>/.claude/skills/seguranca-mercado-livre/`
   - **Ou global (todos os projetos):** `~/.claude/skills/seguranca-mercado-livre/`
2. Pronto. O Claude Code lê o `SKILL.md` e passa a aplicar o padrão sozinho sempre que o
   trabalho tocar o Mercado Livre.

## O que tem dentro

- `SKILL.md` — o padrão completo: limites de API, navegador limpo, escrita segura,
  detecção de contato, estoque Full×Físico, e a postura dos agentes (defesa + perguntas),
  com um checklist de início e um glossário.

## Como saber se está funcionando

Peça algo que toque o ML (ex.: "faça um script que lê meus anúncios"). O Claude deve, por
conta própria, aplicar throttle, manter só leitura, e avisar antes de qualquer escrita. Se
ele ignorar isso, confirme que a pasta está no lugar certo (`.claude/skills/`).
