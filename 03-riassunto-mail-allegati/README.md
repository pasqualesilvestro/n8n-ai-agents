# Riassunto Mail e Allegati (n8n + AI Agent + Gemini)

Workflow n8n per il triage automatico delle email in arrivo su Gmail, con estrazione del testo da allegati PDF e notifica strutturata su Telegram.

![Screenshot del workflow](./workflow-screenshot.png)

## Cosa fa
1. Controlla nuove email tramite **Gmail Trigger** (con download allegati).
2. Tenta l'estrazione del testo dal PDF tramite **Extract from File** (`attachment_0`).
3. Passa i dati all'**AI Agent** (con tool **Gmail** per eventuale recupero messaggio) per produrre un riepilogo fisso: mittente, oggetto, analisi allegato in 3 punti, livello di urgenza e azione consigliata.
4. Invia il risultato su Telegram.

## Stack e nodi principali
* **Trigger:** Gmail Trigger (`poll`, `downloadAttachments: true`)
* **Estrazione:** Extract from File (`pdf`, `attachment_0`)
* **Orchestrazione:** AI Agent (LangChain) + Gmail Tool (`get`)
* **LLM:** Google Gemini Chat Model
* **Output:** Telegram

## Note tecniche / limiti noti
* Nel prompt attuale `allegati` legge `{{ $json.text }}` (stesso campo del corpo), quindi è un buon punto da menzionare come miglioria futura (es. gestione esplicita del caso "nessun allegato" o PDF non leggibile).

## Come provarlo
1. Importa `workflow.json` in n8n.
2. Configura le credenziali Gmail, Gemini e Telegram.
3. Imposta `YOUR_TELEGRAM_CHAT_ID` nel nodo di invio Telegram e attiva il workflow.
