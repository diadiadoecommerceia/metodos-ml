---
name: seguranca-mercado-livre
description: Use SEMPRE que for construir, alterar ou rodar qualquer automação, agente ou script que toque o Mercado Livre — API, conta, anúncios, atendimento (perguntas/reclamações) ou estoque. Define o padrão de segurança da plataforma (o que PODE e o que NÃO PODE) para não queimar a conta e a postura dos agentes de atendimento. Aplique antes de qualquer chamada à API ou resposta a cliente.
---

# 🛡️ Padrão de Segurança — Mercado Livre

Este é o **manual de segurança** para quem automatiza uma operação de Mercado Livre
(seller) com ajuda de IA/scripts. Ele existe por um motivo simples:

> **A conta oficial é o ativo mais valioso da operação.** Um bloqueio, flag de robô ou
> punição por comportamento indevido pode derrubar o faturamento real e é **difícil de
> reverter**. Toda regra aqui protege a conta acima de qualquer ganho de velocidade.

Leia isto **antes** de escrever a primeira linha que fala com o Mercado Livre. Não
precisa copiar nenhuma arquitetura específica — o que importa é seguir o **padrão de
"o que pode / o que não pode"**.

---

## 🥇 As 6 regras de ouro (não violar)

1. **Nunca estourar o limite da API** (erro `429`) nem acionar o anti-robô.
2. **Pesquisa dentro do site do ML só em navegador limpo** (deslogado da conta).
3. **Só leitura por padrão.** Escrita é exceção rara e sempre com aprovação humana.
4. **Nada é enviado ao cliente automaticamente sem revisão** (perguntas, reclamações).
5. **A decisão final é sempre da pessoa dona da conta.** A IA propõe; ela aprova.
6. **Na dúvida, pare e pergunte.** Errar sem volta custa mais que esperar.

O resto do documento detalha cada uma com o **porquê** e o **como aplicar**.

---

## 1. 🚦 Limites da API — nunca cair no `429` / anti-robô

**O que NÃO pode:**
- Disparar rajadas de requisições (loop apertado, varredura de centenas de itens ao vivo).
- Fazer sondagens rápidas em sequência durante testes.
- Ignorar um `429` e repetir na mesma hora.

**O que PODE / como aplicar:**
- **Throttle:** um pequeno `sleep` entre chamadas (ex.: 0,1–0,3s), principalmente em
  varreduras de muitos SKUs.
- **Batches:** buscar em lote quando a API permite (ex.: `/items?ids=` de 20 em 20) em
  vez de 1 chamada por item.
- **Varredura pesada = 1x/dia via cron**, não a cada clique do usuário. Durante o dia,
  ler do **JSON já salvo** (cache) e só recalcular ao vivo quando estiver velho.
- **Respeitar o `Retry-After`** e o backoff do cliente HTTP. Se bater `429`, **recuar de
  verdade** — parar, esperar, reduzir o ritmo. Não insistir.
- **Parar ao primeiro sinal de limite** (429, captcha, resposta estranha).

> **Por quê:** contas oficiais/Platinum são vigiadas. Excesso de chamadas ou padrão de
> bot vira flag. Já é possível bater um `429` num único spike de teste.

---

## 2. 🕵️ Pesquisa no site do ML — só em navegador limpo

**O que NÃO pode:**
- Navegar/pesquisar dentro do Mercado Livre **logado na conta do seller** (ou com
  automação de navegador vinculada a ela).

**O que PODE / como aplicar:**
- Qualquer pesquisa no site (concorrentes, preços, anúncios) → **aba/perfil limpo,
  deslogado**.
- **Ritmo humano**, sem rajadas. Parar ao primeiro captcha/bloqueio.
- Nunca misturar automação de navegador com a sessão autenticada da conta.

> **Por quê:** pesquisar logado (ou associando a atividade à conta) pode acionar a
> proteção anti-robô e colocar a operação real em risco. É o par do item 1: a conta não
> pode ser flagada, nem pela API nem pelo navegador.

---

## 3. ✋ Escrita no Mercado Livre — só com OK, nunca automática

A API do ML permite **ler** e **escrever** (criar/editar/pausar/excluir anúncio, trocar
foto, título, preço, ficha, estoque). Escrever é onde mora o perigo.

**O que NÃO pode:**
- Nenhum **cron** ou fluxo automático escreve anúncio sozinho.
- Escrever sem a pessoa ter aprovado **aquela** mudança.
- Aplicar uma alteração em massa sem prévia de conferência.

**O que PODE / como aplicar:**
- **Só leitura + análise por padrão.** Toda mudança vira uma **proposta** (prévia,
  de→para, planilha) para a pessoa revisar — de preferência **linha por linha** em coisa
  de estoque/preço.
- Só escreve **depois do "pode"**. Em anúncio crítico (campeão de vendas / "curva A"),
  nem por API — propor e deixar a pessoa fazer no editor do ML, ou só com OK explícito
  anúncio por anúncio.

> **Por quê:** escrita automática que falha em silêncio fura estoque, apaga dado e
> bagunça anúncio valioso. A confiança na escrita automática se perde num susto só.

### 3.1 🧩 Anúncio com VARIAÇÃO — mande sempre a lista COMPLETA

Ao escrever num anúncio com variações (cor, tamanho…), **a lista que você envia é tratada
como o conjunto completo**: **o ML APAGA toda variação que você não incluir.**

**Como aplicar (sempre):**
1. **Leia TODAS as variações** do anúncio antes de escrever.
2. Monte a lista com **todas elas**, mudando só o campo necessário e **mantendo as
   outras** (id + campos preservados).
3. **Nunca** mande lista parcial. Uma variação de fora = variação apagada.
4. Em anúncio crítico, nem por API — proponha e deixe a pessoa aplicar no editor.

> **Caso real (anonimizado):** gravar o SKU de **uma** variação mandando só ela na lista
> derrubou a outra variação e achatou o anúncio pra item único. Era um campeão de vendas.

---

## 4. 📞 Detecção de contato — cuidado com números em sequência

O ML pune com força qualquer coisa que pareça **tentativa de levar o cliente pra fora da
plataforma** (passar telefone, WhatsApp, e-mail, link). Isso vale MUITO em respostas
automáticas a perguntas.

**PODE** (característica do produto — o comprador quer saber, costuma estar no anúncio):
- Número curto colado numa unidade: `128GB`, `550ml`, `127V`, `1500W`, `12 meses`,
  `3 divisórias`, `6 peças`.

**NÃO PODE** (vira stand-by / revisão humana):
- Sequência de **5+ dígitos** seguidos (ex.: `10000`).
- Dígitos ligados por **hífen / barra / ponto**: `002456/2021`, `8.02.365-1`, `12345-20`
  (cara de código de homologação, processo, etc.).
- **Telefone**, e-mail (`@`), link (`http` / `www` / `.com` / `.br`).

**Critério assimétrico — na dúvida, BLOQUEIA:** perder um "550ml" pro stand-by custa quase
nada; deixar um número de homologação passar arrisca a conta. Ex.: `10000mAh` (5 dígitos),
por segurança, vai pra revisão humana.

> **Por quê:** o ML pode ler um número em sequência como contato disfarçado — violação
> séria que coloca a conta em risco.

---

## 5. 📦 Estoque — Full nunca se toca, Físico só subtrai

Fundamento (vale pra qualquer seller que usa Full + estoque próprio):

- **Todo anúncio pode ter as DUAS modalidades juntas: Full + Físico.** Não existe
  "anúncio Full" separado.
- **Full** (estoque no galpão do ML): **NUNCA mexer.** Venda Full → o ML cuida sozinho,
  a automação **não faz nada**.
- **Físico** (o estoque que você gerencia): as vendas **Flex / Agência** baixam daqui.

**Travas de segurança de uma automação de estoque (o que a deixa segura):**
1. **Filtrar o tipo da venda:** venda Full → ignora; só Flex/Agência baixam o físico.
   (Senão baixa duas vezes = fura.)
2. **Subtrair o DELTA, nunca "setar valor absoluto":** vendeu 1 → tira 1. Nunca mandar
   "o valor é X" (pode re-adicionar e sobrevender).
3. **Produto com um anúncio só (sem irmão do mesmo SKU) → não faz nada.** O ML já baixou.
4. **Reconciliação só desce** (nunca sobe sozinha).
5. **Aumentar estoque só por ação humana** (nota de entrada / edição manual). A automação
   **NUNCA adiciona sozinha** — só subtrai por venda.

> **Por quê:** um sync que "espelha valor absoluto" de um registro velho já zerou produto
> e furou estoque por dias em silêncio. Motor por subtração + filtro de logística é o que
> torna seguro.

---

## 6. 🥋 Postura dos agentes de atendimento

A IA que fala com o cliente herda uma **doutrina fixa**. Nada disso é enviado sem revisão.

### 6.1 Defesa (reclamações / devoluções) — assertiva, nunca aceita de cara

- **Nunca aceitar devolução/reembolso automaticamente.** Devolução tem custo (frete) e a
  maioria dos casos é reversível.
- **Sempre rebater e ir a fundo:** pedir evidência (foto/vídeo), esgotar orientação e
  verificação técnica. Compradores às vezes omitem ou distorcem informação.
- Só reconhecer devolução se o mediador do ML não deixar alternativa — e **sinalizar isso
  explicitamente** pra pessoa decidir.
- **Foco em oportunidade:** o agente também procura venda perdida, escala, ajuste de preço.

### 6.2 Perguntas (pré-venda) — resposta única e definitiva

- **Só há UMA chance de responder** — o ML não deixa responder de novo. A resposta é
  **completa e definitiva**.
- **NUNCA** dizer "vou confirmar", "retorno em breve", "fico no aguardo", "meu time
  confirma", nem prometer retorno.
- **NUNCA instruir o cliente** ("recomendo que você…", "confirme com seu médico",
  "veja nas avaliações"). Sem conselho ou ordem pessoal.
- **Responder APENAS sobre o produto** (o que é, material, medidas, indicação, conteúdo do
  kit, benefícios), de forma positiva e definitiva.
- Se a resposta não está na ficha/descrição, **pesquisar em fonte confiável** (site do
  fabricante, ficha oficial) e responder **com certeza** — nunca "vou verificar".
- **Sem número em sequência / código** na resposta (ver item 4 — risco de "passar
  contato").
- **Sem emoji.**
- **Na dúvida, STAND-BY:** não responde automático, deixa pra revisão humana. Melhor não
  responder agora do que postar errado sem volta.

> **Por quê:** só existe uma resposta possível por pergunta. Prometer retorno, instruir o
> cliente ou postar um código queima a chance e/ou arrisca a conta.

---

## ✅ Checklist rápido pra quem está começando

Antes de rodar qualquer coisa que fale com o ML, confirme:

- [ ] Tem **throttle** entre as chamadas? Varredura pesada está **1x/dia no cron**, não ao vivo?
- [ ] Pesquisa no site do ML está em **navegador limpo** (deslogado)?
- [ ] O fluxo é **só leitura**? Se escreve, tem **aprovação humana** por mudança?
- [ ] Anúncio com variação: a lista enviada está **completa**?
- [ ] Resposta ao cliente passa pela regra de **número em sequência** (item 4)?
- [ ] Automação de estoque **só subtrai** por venda Flex/Agência e **nunca toca no Full**?
- [ ] Toda resposta/ação sensível **espera revisão humana** antes de sair?
- [ ] **Na dúvida, parou e perguntou** em vez de agir?

Se qualquer item ficou em branco, **não rode ainda.**

---

## 📖 Glossário curto

- **Full** (Fulfillment): estoque guardado no galpão do Mercado Livre; o ML gerencia. Não se toca.
- **Físico** (estoque próprio / `seller_warehouse`): o estoque que o seller gerencia.
- **Flex** (self-service): entrega feita pelo próprio seller no mesmo dia.
- **Agência** (cross-docking / drop-off): seller leva o pacote a um ponto/agência do ML.
- **Curva A:** anúncio campeão de vendas — o mais valioso, mexer com o máximo de cuidado.
- **429:** erro HTTP de "excedeu o limite de requisições" da API. O sinal de alerta nº 1.
- **Stand-by:** deixar a resposta/ação esperando revisão humana em vez de agir automático.

---

*Padrão de segurança para automação de Mercado Livre. Adapte os detalhes técnicos à sua
stack — o que não muda são as regras de "o que pode / o que não pode".*
