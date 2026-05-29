# 🤖 Recepcionista de IA para Clínicas (WhatsApp)

> Agente de IA conversacional que **atende, qualifica e agenda** pacientes no WhatsApp, 24 horas por dia — direto integrado ao CRM da clínica.

[![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)](https://n8n.io)
[![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)](https://openai.com)
[![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)](https://supabase.com)
![Status](https://img.shields.io/badge/status-produção-success)

> 🔒 **Case anonimizado.** Sem nome de cliente, credenciais ou dados reais.

---

## 🎯 O problema

Clínica recebe dezenas de mensagens por dia no WhatsApp — muitas vindas de anúncio no Instagram/Facebook. A recepção não dá conta:

- Lead que manda mensagem **fora do horário** não recebe resposta e some.
- Cliente manda mensagem **picotada** ("oi" / "queria um preço" / "de limpeza") e ninguém entende o contexto.
- Manda **áudio**, e ninguém ouve na hora.
- Ninguém sabe **de qual anúncio** o paciente veio — então não dá pra saber qual campanha traz cliente de verdade.

Resultado: dinheiro de tráfego desperdiçado e lead esfriando na fila.

## ✅ A solução

Um **agente de IA** plugado no número de WhatsApp da clínica que:

- Responde em **segundos**, a qualquer hora.
- Entende **texto, áudio (transcrição via Whisper) e imagem**.
- **Junta as mensagens picotadas** antes de responder (buffer inteligente).
- Identifica **de qual anúncio** o lead veio e grava a atribuição no CRM.
- **Recua automaticamente** se um atendente humano assumir a conversa.
- Agenda consultas chamando ferramentas de agenda ([ai-scheduling-tools](https://github.com/iTristaoo/ai-scheduling-tools)) e consulta a base da clínica via RAG ([rag-knowledge-base](https://github.com/iTristaoo/rag-knowledge-base)).

---

## 🏗️ Arquitetura

```mermaid
flowchart TD
    WA[📱 WhatsApp do cliente] -->|webhook| GATE{Porteiro:<br/>é mensagem real?}
    GATE -->|evento de conexão / msg própria / apagada| DROP[descarta]
    GATE -->|sim| LID[Resolve telefone real<br/>identificador anônimo @lid]
    LID --> CRM{Contato existe<br/>no CRM?}
    CRM -->|tem dono humano| STOP[IA não atropela]
    CRM -->|novo / da IA| ADS[Atribuição de anúncio<br/>Meta Graph API]
    ADS --> DB[(Supabase<br/>grava lead + origem)]
    DB --> MEDIA{Tipo de mídia}
    MEDIA -->|áudio| WHISPER[Transcreve<br/>Whisper]
    MEDIA -->|texto / imagem| TXT[Texto normalizado]
    WHISPER --> BUFFER
    TXT --> BUFFER[⏳ Buffer 30s<br/>junta msgs picotadas]
    BUFFER --> AGENT[🧠 Agente de IA<br/>OpenAI + tools + memória]
    AGENT -->|consulta agenda / preços| TOOLS[Tools: agenda, RAG, notas]
    AGENT --> OUT[📤 Resposta no WhatsApp]
```

### Como funciona, em etapas

1. **Entrada e validação** — todo evento do WhatsApp cai num webhook. Um "porteiro" descarta o que não é mensagem de cliente (evento de conexão, mensagem que a própria clínica enviou, mensagem apagada).
2. **Resolução de identidade** — as APIs não-oficiais do WhatsApp passaram a mandar um identificador anônimo (`@lid`) no lugar do telefone. O fluxo descobre o telefone real por trás dele e migra o histórico da conversa sem perder contexto.
3. **Triagem no CRM** — busca o contato (cobrindo as duas formas do 9º dígito). Se já tem um atendente humano dono, a IA **não age**.
4. **Atribuição de anúncio** — quando o lead clica em "Enviar mensagem" num anúncio, o WhatsApp carrega uma etiqueta escondida. O fluxo lê o anúncio na Meta Graph API e grava a origem (campanha/criativo) no CRM e no banco. (Detalhe em [meta-ads-attribution](https://github.com/iTristaoo/meta-ads-attribution).)
5. **Normalização de mídia** — áudio vira texto via Whisper; imagem usa a legenda; texto segue direto.
6. **Buffer anti-atropelo** — espera ~30s juntando os balões picotados e responde **uma vez só**, com o contexto completo.
7. **Agente de IA** — recebe a mensagem consolidada + memória da conversa, decide o que fazer e chama ferramentas (agenda, base de conhecimento, anotação no CRM).

---

## 🧩 Destaques técnicos

- **Buffer com deduplicação:** cada balão abre uma janela de espera própria, mas só a **última** mensagem segue — as anteriores morrem. 3 mensagens entram → 1 resposta sai.
- **Resolução de `@lid`** feita em Code node (não Edit Fields), porque o WhatsApp envia o identificador em campos diferentes a cada vez — só código consegue procurar em vários lugares e cortar o sufixo.
- **Memória de conversa** persistida em Postgres (chave = número do lead), compartilhada com o fluxo de follow-up, então a IA "lembra" da conversa original.
- **Arquitetura de agente com tools** — o cérebro (LLM) decide *quando* chamar cada ferramenta (agendar, buscar preço, anotar no CRM) em vez de um fluxo rígido de if/else.
- **Roteamento multi-número** — suporta múltiplos números/instâncias de WhatsApp por clínica, roteando cada mensagem para o agente certo e marcando a origem no banco.

## 🧰 Stack

| Camada | Tecnologia |
|---|---|
| Orquestração | n8n (self-hosted) |
| LLM | OpenAI (chat + Whisper para áudio) |
| Memória / dados | Supabase (Postgres) |
| CRM | GoHighLevel |
| Atribuição | Meta Graph API |
| Cache / buffer | Redis |

## 📈 Resultados

- ⏱️ **Primeira resposta em segundos**, a qualquer hora — nenhum lead esfria esperando.
- 🌙 **Atende fora do horário comercial e nos fins de semana** — antes, essas mensagens ficavam sem resposta.
- 📅 Conduz o lead da primeira mensagem até o **agendamento**, sem intervenção humana.
- 💬 Entende texto, áudio e imagem — o paciente se comunica como faria com uma pessoa.

<!-- iTristaoo: quando tiver número real, troque/some aqui (ex: "primeira resposta de ~4h → <30s", "X% dos atendimentos fora do horário"). Não invente. -->

---

## 🔗 Projetos relacionados

- [ai-scheduling-tools](https://github.com/iTristaoo/ai-scheduling-tools) — as ferramentas de agenda que este agente chama
- [rag-knowledge-base](https://github.com/iTristaoo/rag-knowledge-base) — a base de conhecimento que alimenta as respostas
- [ai-followup-automation](https://github.com/iTristaoo/ai-followup-automation) — reativação dos leads que pararam de responder
- [ai-sdr-whatsapp](https://github.com/iTristaoo/ai-sdr-whatsapp) — variação SDR sobre a mesma fundação
- [n8n-observability](https://github.com/iTristaoo/n8n-observability) — monitora as falhas deste fluxo

---

## 📲 Quer um agente desses no seu negócio?

**Construo automações e agentes de IA sob medida.** Bora conversar — me chama.

<!-- iTristaoo: troque pelos seus links reais → ex: [WhatsApp](https://wa.me/55SEUNUMERO) · [Email](mailto:seu@email.com) -->
