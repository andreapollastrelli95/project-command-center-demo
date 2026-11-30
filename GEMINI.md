# Project Command Center (demo)

Istruzioni per l’assistente di programmazione. Rispondi sempre in italiano. Prima di modificare: fai una copia della cartella.
Dopo ogni modifica: prova che l’app si apra e funzioni da PC e da iPhone (versione web). Mai chiavi, password o dati personali nei commit.
Tutto deve restare gratuito: nessuna soluzione che richieda una carta o un piano a pagamento. Non cancellare file o servizi senza chiedere: spostali in `_da_eliminare/`.

## 1. A cosa serve
Progetti, task, milestone e decisioni.
La demo pubblica usa solo dati inventati salvati nel browser.
La copia personale è locale sul PC (con server Node).

## 2. Struttura
- src/ – app
- server/server.cjs – server locale e AI
- electron/ – finestra desktop
- ramo gh-pages – sito pubblicato

## 3. Avvio e pubblicazione
```
npm install
Locale:  npm run dev
Build:   npm run build
Pubblicare la demo: il sito è il ramo gh-pages (copiare lì il contenuto di dist/ e fare push)
```

## 4. Dati e backup
Demo: solo nel browser. Copia personale: %USERPROFILE%\.app-personali\data\. Backup: copiare quella cartella.

## 5. Variabili d’ambiente e chiavi (solo i nomi)
- GEMINI_API_KEY, GEMINI_MODEL (file %USERPROFILE%\.app-personali\gemini.env, mai su GitHub)

## 6. Cosa NON va toccato
- La demo pubblica non deve contenere dati veri
- La cartella .app-personali non va mai caricata

## 7. Problemi più probabili
1. **Quota Gemini esaurita (errore 429)** – Si ricarica da sola ogni giorno (verso le 9 italiane). Controlla su aistudio.google.com/usage. Non attivare la fatturazione. La stessa chiave è usata da più app: conviene una chiave diversa per progetto.
2. **Deploy o avvio fallito** – Deploy fallito: su GitHub apri Actions (o in Cloudflare Pages > Deployments), leggi l’errore in rosso, correggi, fai di nuovo push. Per tornare indietro: git revert HEAD && git push.
3. **PC e iPhone non si sincronizzano** – Chiudi del tutto l’app sul telefono e riaprila; controlla di essere entrato con lo stesso account; in Safari: Impostazioni > Safari > Avanzate > Dati dei siti, cancella solo questo sito.
4. **Servizio gratuito in sospensione** – Supabase va in pausa dopo 7 giorni senza uso (pannello > Restore). Neon si risveglia da solo. GitHub spegne i lavori programmati dopo 60 giorni di inattività sui repository pubblici (Actions > Enable).
5. **Chiave scaduta, revocata o non valida** – Crea una nuova chiave su aistudio.google.com/apikey, mettila dove indicato nella sezione 5, riprova, poi elimina la vecchia.

## 8. Aggiornare il modello Gemini
Dove sono scritti i modelli:
- server/server.cjs: GEMINI_MODEL predefinito

Come aggiornare:
1. Pagina ufficiale delle dismissioni: https://ai.google.dev/gemini-api/docs/deprecations
2. Pagina dei modelli gratuiti: https://ai.google.dev/gemini-api/docs/pricing (colonna Free Tier)
3. Elenco dei modelli disponibili per la tua chiave (PowerShell):
   (Invoke-RestMethod "https://generativelanguage.googleapis.com/v1beta/models?pageSize=200" -Headers @{"x-goog-api-key"=$env:GEMINI_API_KEY}).models.name
4. Preferisci gli alias gemini-flash-latest e gemini-flash-lite-latest come riserva: seguono da soli le novità.
5. Voce (a dicembre 2026): gemini-3.8-flash-lite-tts e gemini-3.8-flash-tts; con due voci ogni battuta va in una "part" con speechMetadata.speaker.
6. Dopo la modifica: avvia i test, prova l’app, pubblica.
