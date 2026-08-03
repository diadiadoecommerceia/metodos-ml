---
name: auditoria-seguranca-app
description: Use SEMPRE que for revisar a segurança de uma aplicação/sistema (antes de subir pra produção, ou periodicamente) — achar e corrigir falhas com ajuda de IA. Define o método de auditoria em partes (OWASP), as frentes a checar (acesso, segredos, injeção), o ciclo achar→verificar→corrigir→re-auditar e um checklist das falhas mais comuns. Aplique antes de colocar qualquer sistema no ar.
---

# 🔒 Auditoria de Segurança de Aplicação (com IA)

Método para **achar e corrigir falhas de segurança** de um sistema antes de ele ir pro ar
(e de tempos em tempos depois). A IA foi treinada em bilhões de linhas de código e enxerga
falhas que passam despercebidas — mas só se você conduzir a auditoria com método.

> **A ideia:** segurança não é um extra no fim — é parte de construir. Um sistema que mexe
> com contas, dinheiro ou dados de clientes **precisa** passar por auditoria antes de
> publicar. Vale pra qualquer app: site, SaaS, automação, área de membros.

---

## 🧭 O método: auditar EM PARTES (não o sistema todo de uma vez)

Não jogue o sistema inteiro pra IA e peça "acha as falhas". Ela se perde e passa batido.
**Divida a arquitetura** e audite uma área por vez:

1. Liste as **peças** do sistema (login, cadastro, banco de dados, rotas públicas, upload,
   integração com API externa…).
2. Audite **uma de cada vez** — ex.: *"audita a segurança da minha tela de login"*, depois
   *"audita o cadastro"*, depois *"audita o endpoint público de webhook"*.
3. Comece pelas **partes que o mundo alcança sem senha** (rotas públicas) — é por onde um
   atacante entra.

Dá pra rodar as frentes **em paralelo** (uma IA por frente) e depois juntar os achados.

---

## 🔎 As frentes a checar (baseadas no OWASP Top 10)

### 1. Controle de acesso (quem pode o quê)
- Alguma rota que **deveria** exigir login está aberta sem login?
- Um usuário de **nível baixo** (cliente/funcionário) consegue chegar em área de **admin**
  ou nos **dados de outro** cliente? (isolamento entre contas/tenants)
- A sessão **pode ser revogada**? (trocar a senha derruba os acessos antigos?)
- Tem **2FA** onde importa? A trava de **força-bruta** do login funciona (e não trava o dono)?

### 2. Segredos e dados sensíveis
- Alguma **senha/token/chave** aparece numa resposta da API ou na tela? (nunca pode)
- Segredos ficam **só no servidor** (arquivo `.env`), **nunca** no código do site nem no
  Git? Tem `.gitignore` protegendo o `.env`?
- Erros mostram **detalhe interno** (caminho de arquivo, stack) pro usuário? (vaza pista)
- Senhas são guardadas com **hash forte** (bcrypt/argon2/PBKDF2), não SHA-256 cru?

### 3. Entrada e injeção
- Todo dado que vem do usuário é **validado**? (formato, tamanho)
- **SSRF:** o sistema "abre" alguma URL que o usuário mandou? → só permitir domínios da
  allowlist e **bloquear endereços internos** (127.0.0.1, 169.254.169.254…).
- **Path traversal:** algum nome de arquivo é montado com dado do usuário? (`../` escapa)
- **XSS / injeção de código:** dado do usuário é jogado direto no HTML/consulta?
- **DoS:** tem **limite de tamanho** de requisição? (corpo gigante derruba a memória)

---

## 🔁 O ciclo: achar → verificar → corrigir → re-auditar

1. **Achar** — a IA lista as falhas com: gravidade, onde está, como seria explorada.
2. **Priorizar** — Crítico → Alto → Médio → Baixo. Trata os graves primeiro.
3. **Verificar (não confiar cego)** — confirme o achado no código antes de corrigir. IA às
   vezes dá alarme falso; a verificação evita mexer no que não é problema.
4. **Corrigir na RAIZ** (não o sintoma) — e sempre com **teste** que prova a correção.
5. **Re-auditar** — depois de corrigir, roda de novo até não sobrar falha grave. Corrigir
   pode revelar problema novo.

> **Red team × Blue team:** o "time de ataque" (red) tenta achar e explorar as falhas; o
> "time de defesa" (blue) corrige e reforça. A IA faz os dois papéis — peça os dois.

---

## ✅ Checklist das falhas mais comuns (exemplos reais pra procurar)

- [ ] **Rota pública sem trava** — endpoint que deveria pedir login e não pede.
- [ ] **SSRF** — servidor abre link/URL que o usuário mandou, sem allowlist.
- [ ] **Abuso de endpoint público** — dá pra floodar e forçar chamadas/custo (rate-limit!).
- [ ] **Sessão não revogável** — trocar a senha não derruba cookies antigos.
- [ ] **Hash de senha fraco** — SHA-256 cru em vez de bcrypt/argon2/PBKDF2.
- [ ] **"Abre sem senha"** — se a variável de senha sumir, o sistema fica público sem aviso.
- [ ] **Segredo com fallback fraco** — chave de assinatura caindo num valor padrão/hardcoded.
- [ ] **Path traversal** — nome de arquivo montado com dado do usuário (`../`).
- [ ] **Sem limite de tamanho** de requisição (DoS de memória).
- [ ] **Mensagem de erro crua** vazando caminho/detalhe interno.
- [ ] **Ação disparável por link (CSRF)** — troca de estado num GET em vez de POST.
- [ ] **XXE** — parser de XML inseguro (use um parser que desabilita entidades externas).

---

## 🥇 Regras de ouro (o que NUNCA pode)

- **Segredos só no servidor** (`.env`, permissão fechada). Nunca no código do site, nunca no
  Git, nunca numa resposta de API, nunca compartilhados.
- **Comparar senha/token em tempo constante** (não vazar por tempo de resposta).
- **Menor privilégio** — cada usuário só alcança o que precisa. Funcionário ≠ dono.
- **Validar toda entrada** e **negar por padrão** (na dúvida, bloqueia).
- **Testar cada correção** — sem teste, a falha volta.

---

*Método de auditoria de segurança para qualquer aplicação. Audite em partes, verifique antes
de corrigir, conserte na raiz com teste, e re-audite. Segurança é parte de construir — não o
último passo.*
