# 📅 Assistente Telegram per Google Calendar (n8n + AI Agent)

Workflow n8n che trasforma un bot Telegram in un assistente personale per fissare appuntamenti su Google Calendar usando linguaggio naturale.

![Screenshot del workflow](./workflow-screenshot.png)

## 🎯 Cosa fa
L'utente scrive un messaggio libero su Telegram (es. *"Fissa riunione progetto domani alle 15"*). L'agente AI:
1. Riceve il testo tramite **Telegram Trigger**.
2. Usa **data e ora attuali (`Europe/Rome`)** passate nel prompt per risolvere riferimenti relativi (*"domani"*, *"prossimo venerdì"*).
3. Mantiene il contesto della singola chat tramite **Simple Memory** (`chat.id`).
4. Estrae titolo, inizio e fine (applicando in automatico una durata di **1 ora** se non specificata).
5. Crea l'evento tramite il tool **Google Calendar** e risponde su Telegram con conferma.

## 🛠️ Stack e nodi principali
* **Trigger / Output:** Telegram (`telegramTrigger`, `telegram`)
* **Orchestrazione:** AI Agent (LangChain node su n8n)
* **LLM:** Groq Chat Model (`openai/gpt-oss-20b`)
* **Memoria:** Window Buffer Memory indicizzata per `chat.id`
* **Tool:** Google Calendar (`create event` con parametri estratti via `$fromAI`)

## 💡 Cosa ho imparato / note progettuali
* Gestione del fuso orario direttamente nel system prompt per evitare errori sulle date relative.
* Fallback implicito sulla durata dell'evento (1 ora di default) per ridurre i passaggi inutili.
* Isolamento della memoria conversazionale per utente tramite chiave `sessionKey` legata alla chat Telegram.

## 🚀 Come provarlo
1. Importa `workflow.json` nella tua istanza n8n.
2. Configura le tue credenziali per **Telegram**, **Groq** e **Google Calendar**.
3. Seleziona il tuo calendario nel nodo *Create an event in Google Calendar*.
4. Attiva il workflow e invia un messaggio al bot.
