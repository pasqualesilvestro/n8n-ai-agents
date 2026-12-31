# 🕒 Orario Docenti Telegram (n8n + AI Agent + Supabase)

Workflow n8n che risponde a domande su orari di uscita, giorni liberi e buchi orari sovrapposti interrogando una tabella su Supabase.

![Screenshot del workflow](./workflow-screenshot.png)

## 🎯 Cosa fa
1. Riceve una domanda su Telegram (**Telegram Trigger**).
2. Passa all'**AI Agent** data/ora `Europe/Rome` e regole di dominio (uscita = ultima `ora_fine`, pause 10:00–10:10 e 12:00–12:10 ignorate, testo puro senza Markdown).
3. Consulta la tabella `orari_docenti` tramite **Supabase Tool**.
4. Ripulisce eventuali underscore nell'output con un nodo **Code (JavaScript)** e invia la risposta su Telegram.

## 🛠️ Stack e nodi principali
* **Trigger / Output:** Telegram (`telegramTrigger`, `telegram`)
* **Orchestrazione:** AI Agent (LangChain)
* **LLM:** Groq Chat Model (`qwen/qwen3.8-27b`)
* **Data Tool:** Supabase (`getAll` su `orari_docenti`)
* **Post-processing:** Code node (JS) per normalizzare il testo

## 🚀 Come provarlo
1. Crea su Supabase la tabella `orari_docenti` (`docente`, `giorno`, `ora_inizio`, `ora_fine`).
2. Importa `workflow.json` in n8n e imposta il tuo `projectRef` nel nodo Supabase.
3. Collega le credenziali Telegram, Groq e Supabase.
