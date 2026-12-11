# 🌸 MammaSalute

App mobile per monitorare **peso, pressione e circonferenza addominale** durante la gravidanza e **cronometrare le contrazioni**, con sincronizzazione realtime su **Google Sheets**.
Dopo il parto si può attivare la **sezione bimbo 👶**: poppate, cambi pannolino, medicine e crescita (peso e altezza) del neonato.

Nessun server, nessun account da creare: si accede con Google e i dati restano in un foglio di calcolo nel **tuo** Google Drive. Si installa sul telefono come una normale app (PWA).

### 👉 [Apri l'app: andreapazzo.github.io/MammaSalute](https://andreapazzo.github.io/MammaSalute/)

Aprila dal browser del telefono (Chrome su Android) e scegli **"Aggiungi a schermata Home"** / **"Installa app"** per averla come una normale app.

## Schermate

> Le schermate mostrano dati di esempio.

<table>
  <tr>
    <td align="center" width="33%"><img src="screenshots/01-login.png" width="240" alt="Schermata di accesso"><br><b>Accesso con Google</b><br><sub>Un tap e sei dentro: il foglio Sheets viene creato in automatico.</sub></td>
    <td align="center" width="33%"><img src="screenshots/02-home.png" width="240" alt="Home"><br><b>Home</b><br><sub>Settimana di gestazione, ultimi valori e variazione rispetto alla misura precedente. In alto 🔄 per ricaricare i dati e ⚙️ per le impostazioni.</sub></td>
    <td align="center" width="33%"><img src="screenshots/03-nuovo-rilevamento.png" width="240" alt="Nuovo rilevamento"><br><b>Nuovo rilevamento</b><br><sub>Peso, pressione e circonferenza sono indipendenti: compili solo quello che hai misurato. La settimana viene proposta in automatico.</sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="screenshots/04-grafico-peso.png" width="240" alt="Grafico peso"><br><b>Andamento del peso</b><br><sub>Valore iniziale, attuale e variazione complessiva.</sub></td>
    <td align="center" width="33%"><img src="screenshots/05-grafico-pressione.png" width="240" alt="Grafico pressione"><br><b>Pressione arteriosa</b><br><sub>Sistolica e diastolica con le soglie di ipertensione (140/90 mmHg).</sub></td>
    <td align="center" width="33%"><img src="screenshots/06-grafico-circonferenza.png" width="240" alt="Grafico circonferenza"><br><b>Circonferenza addominale</b><br><sub>La crescita della pancia settimana dopo settimana.</sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="screenshots/07-storico.png" width="240" alt="Storico"><br><b>Storico</b><br><sub>Tutti i rilevamenti con le note, eliminabili singolarmente.</sub></td>
    <td align="center" width="33%"><img src="screenshots/08-contrazioni.png" width="240" alt="Contrazioni"><br><b>Contrazioni</b><br><sub>Durata, intervallo e medie dell'ultima ora, con avviso secondo la regola 5-1-1.</sub></td>
    <td align="center" width="33%"><img src="screenshots/09-contrazione-in-corso.png" width="240" alt="Contrazione in corso"><br><b>Contrazione in corso</b><br><sub>Un tocco all'inizio, uno alla fine: ogni contrazione finisce nel foglio <i>Contrazioni</i> di Sheets.</sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="screenshots/10-poppate.png" width="240" alt="Poppate"><br><b>👶 Poppate</b><br><sub>Seno sinistro, destro o biberon: propone il seno opposto all'ultimo. Inizio, durata e fine si calcolano a vicenda; note facoltative e grafico degli ultimi 7 giorni.</sub></td>
    <td align="center" width="33%"><img src="screenshots/11-poppata-in-corso.png" width="240" alt="Poppata in corso"><br><b>👶 Poppata in corso</b><br><sub>"Avvia poppata" fa partire il timer, che resta attivo anche chiudendo l'app: fine, cambio seno o annulla con un tocco.</sub></td>
    <td align="center" width="33%"><img src="screenshots/12-pannolini.png" width="240" alt="Pannolini"><br><b>👶 Pannolini</b><br><sub>Un tap per pipì, cacca o entrambi, con note facoltative: conteggi di oggi, ultimo cambio e grafico degli ultimi 7 giorni.</sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="screenshots/13-medicine.png" width="240" alt="Medicine"><br><b>👶 Medicine</b><br><sub>Un tap quando dai fermenti, vitamina D o K: data e ora finiscono nel foglio <i>Medicine</i>, con lo stato di oggi.</sub></td>
    <td align="center" width="33%"><img src="screenshots/14-crescita.png" width="240" alt="Crescita"><br><b>👶 Crescita</b><br><sub>Peso e/o altezza del bimbo con grafico dell'andamento e incremento in grammi.</sub></td>
    <td align="center" width="33%"><img src="screenshots/15-impostazioni.png" width="240" alt="Impostazioni"><br><b>Impostazioni</b><br><sub>Attiva la sezione bimbo, imposta nome, sesso (azzurro/rosa) e data di nascita; si passa da 🤰 a 👶 in alto. Sono salvate nel foglio, quindi valgono per chi lo condivide.</sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="screenshots/16-impostazioni-medicine.png" width="240" alt="Configurazione medicine"><br><b>Medicine da dare</b><br><sub>Aggiungi, togli e riordina le medicine del bimbo che compaiono come pulsanti.</sub></td>
    <td align="center" width="33%"><img src="screenshots/17-foglio-dati.png" width="240" alt="Foglio dati"><br><b>Foglio dati</b><br><sub>Collega un foglio esistente (anche condiviso dal papà), creane uno nuovo per un secondo figlio, passa da uno all'altro.</sub></td>
    <td align="center" width="33%"><img src="screenshots/18-ricollega.png" width="240" alt="Ricollegati a Google"><br><b>Ricollegati a Google</b><br><sub>Quando la sessione Google scade, un popup (e il badge ⚠️ Ricollega) ricorda quanti dati sono rimasti solo sul telefono.</sub></td>
  </tr>
  <tr>
    <td colspan="3" valign="middle">
      <b>In breve</b>
      <ul>
        <li>📱 Installabile su Android come app, con icona in home</li>
        <li>📊 Dati salvati in tempo reale su Google Sheets, esportabili e condivisibili col medico</li>
        <li>👨‍👩‍👧 Mamma e papà possono usare lo stesso foglio da due telefoni: 🔄 (o il ritorno nell'app) ricarica quello che ha salvato l'altro</li>
        <li>⏱️ Cronometro contrazioni e timer delle poppate che salvano anche offline e sincronizzano appena torna la rete</li>
        <li>👶 Sezione bimbo opzionale (poppate, pannolini, medicine e crescita), separata da quella della mamma</li>
        <li>🔒 Ogni utente ha il proprio file: l'app non vede nient'altro del tuo Drive</li>
        <li>🆓 Gratuita, open source, senza pubblicità né backend</li>
      </ul>
    </td>
  </tr>
</table>

## Struttura file

```
mammasalute/
├── index.html          ← App principale
├── manifest.json       ← Configurazione PWA
├── sw.js               ← Service Worker (cache offline)
├── icons/
│   ├── icon-72x72.png
│   ├── icon-96x96.png
│   ├── icon-128x128.png
│   ├── icon-144x144.png
│   ├── icon-152x152.png
│   ├── icon-192x192.png
│   ├── icon-384x384.png
│   └── icon-512x512.png
└── screenshots/
    ├── screenshot-portrait.png   ← usata dal manifest PWA
    └── 01-login.png … 18-ricollega.png   ← schermate del README
```

---

## 1. Configurazione Google OAuth (una volta sola, come sviluppatore)

### A. Crea il progetto su Google Cloud
1. Vai su [console.cloud.google.com](https://console.cloud.google.com)
2. **New Project** → dai un nome (es. "MammaSalute")
3. Seleziona il progetto

### B. Abilita le API
1. **API & Services → Library**
2. Cerca e abilita **Google Sheets API** → Enable
3. Cerca e abilita **Google Drive API** → Enable

### C. Configura la schermata OAuth
1. **API & Services → OAuth consent screen**
2. Tipo: **External** → Create
3. Compila: nome app ("MammaSalute"), email supporto
4. Scopes: aggiungi `spreadsheets` e `drive.file`
5. Test users: aggiungi le email degli utenti finché l'app è in test
   *(Per renderla pubblica a tutti: pubblica l'app → "Publish App")*

### D. Crea il Client ID
1. **API & Services → Credentials → Create Credentials → OAuth 2.0 Client ID**
2. Tipo: **Web application**
3. Nome: "MammaSalute Web"
4. **Authorized JavaScript origins** — aggiungi il dominio dove pubblichi l'app:
   - `https://tuodominio.com`
   - `https://tuousername.github.io` (se usi GitHub Pages)
   - `http://localhost:8080` (per test locale)
5. Copia il **Client ID** generato

### E. Inserisci il Client ID nell'app
Apri `index.html`, trova la riga:
```javascript
const CLIENT_ID = 'IL_TUO_CLIENT_ID.apps.googleusercontent.com';
```
Sostituiscila con il tuo Client ID reale.

---

## 2. Pubblicazione (HTTPS obbligatorio per PWA)

### Opzione A — GitHub Pages (gratuito, consigliato)
```bash
# Crea repository su github.com
git init
git add .
git commit -m "MammaSalute v1"
git remote add origin https://github.com/TUOUSERNAME/mammasalute.git
git push -u origin main

# Abilita GitHub Pages:
# Settings → Pages → Source: main branch → /root
# URL: https://TUOUSERNAME.github.io/mammasalute/
```
Aggiungi `https://TUOUSERNAME.github.io` agli Authorized JavaScript origins su Google Cloud.

### Opzione B — Netlify (drag & drop)
1. Vai su [netlify.com](https://netlify.com)
2. Trascina la cartella `mammasalute/` nella dashboard
3. Ottieni un URL tipo `https://mammasalute.netlify.app`

### Opzione C — Test locale
```bash
cd mammasalute
python3 -m http.server 8080
# Apri http://localhost:8080
```

---

## 3. Installazione su Android

1. Apri l'URL dell'app in **Chrome per Android**
2. Appare il banner "Installa l'app" → tocca per installare
3. Oppure: menu Chrome (⋮) → **"Aggiungi alla schermata Home"**
4. L'app appare come icona nativa, si apre senza barra del browser

---

## Come funziona per gli utenti finali

1. Aprono l'URL dell'app
2. Toccano **"Accedi con Google"** → scelgono il loro account
3. L'app crea automaticamente un file **"MammaSalute – Monitoraggio Gravidanza"** nel loro Google Drive
4. Ogni rilevamento viene salvato in tempo reale nel loro foglio Google Sheets
5. Il file è accessibile anche direttamente da Google Drive / Sheets
6. L'accesso resta memorizzato sul telefono: quando la sessione Google scade (dopo circa un'ora) basta un tap su **"Continua"** o **"Ricollegati"** per riprendere, senza perdere i dati inseriti nel frattempo

---

## Funzionalità

- ✅ Registrazione peso, pressione sistolica/diastolica e circonferenza addominale con data
- ✅ Ogni dato (peso, pressione, circonferenza) può essere raccolto singolarmente: non serve compilarli tutti insieme
- ✅ Stepper per settimana di gestazione, proposta in automatico in base ai rilevamenti precedenti
- ✅ Note opzionali per ogni rilevamento
- ✅ Grafici andamento peso, pressione e circonferenza, con confronto rispetto all'ultima rilevazione dello stesso dato
- ✅ Linee di soglia ipertensione (140/90 mmHg)
- ✅ Storico completo con eliminazione
- ✅ Cronometro contrazioni (durata, intervallo, medie dell'ultima ora, avviso regola 5-1-1), salvate nel foglio `Contrazioni` dello stesso file — con coda locale se manca la rete o la sessione è scaduta
- ✅ **Sezione bimbo** attivabile da Impostazioni (⚙️), con selettore 🤰 / 👶 in alto per passare da una sezione all'altra (la parte mamma resta utilizzabile anche dopo il parto):
  - 🍼 **Poppate** — seno sinistro, seno destro o biberon, con durata in minuti (seno) o ml (biberon) facoltativi e note; propone il seno opposto all'ultimo usato, conteggi del giorno e grafico ultimi 7 giorni. Salvate nel foglio `Poppate`, con coda locale offline
    - **Timer**: "▶ Avvia poppata" per il seno, poi "Fine poppata" registra inizio e durata; "Passa al seno" chiude la poppata e apre quella sull'altro seno, "Annulla" la scarta. Il timer sopravvive alla chiusura dell'app e avvisa se resta acceso da più di 90 minuti
    - **Inserimento a mano**: inizio, durata e ora di fine sono collegati — scrivi la durata o l'ora di fine e l'altra si calcola da sola (anche a cavallo della mezzanotte)
  - 💊 **Medicine** — medicine configurabili da Impostazioni (di default fermenti lattici, vitamina D, vitamina K): un tap registra la somministrazione con data e ora, con lo stato "data oggi / non ancora". Salvate nel foglio `Medicine`, con coda locale offline
  - 🧷 **Pannolini** — un tap per pipì, cacca o entrambi (anche con orario diverso da "adesso" e con note facoltative), conteggi del giorno, tempo dall'ultimo cambio, grafico ultimi 7 giorni. Salvati nel foglio `Pannolini`, con coda locale offline come le contrazioni
  - 📏 **Crescita** — peso (kg o grammi) e/o altezza con grafico dell'andamento, salvati nel foglio `Crescita`
  - Nome, sesso e data di nascita (opzionali): la sezione è azzurra per un maschio e rosa per una femmina, e l'età del bimbo compare accanto ai dati
- ✅ Sync realtime Google Sheets
- ✅ Pulsante 🔄 in alto per ricaricare dal foglio i dati salvati da un altro dispositivo (es. il papà) senza riavviare l'app; la stessa ricarica avviene da sola quando l'app torna in primo piano
- ✅ Sessione persistente: alla scadenza del token Google si rientra con un tap. Nel frattempo i dati restano in coda sul telefono, il badge in alto diventa **⚠️ Ricollega** e un popup ricorda di ricollegarsi indicando quanti dati non sono ancora stati inviati (al rientro nell'app e al massimo ogni 15 minuti; mai durante le contrazioni)
- ✅ PWA installabile su Android
- ✅ Service Worker per funzionamento offline (UI)
- ✅ Ogni utente ha il proprio file Drive separato
- ✅ **Più fogli e condivisione** (Impostazioni → Foglio dati): collega un foglio Google Sheets esistente incollandone il link (in qualsiasi cartella, o condiviso da un altro account come Editor: mamma e papà vedono e scrivono gli stessi dati), crea un nuovo foglio (es. per un secondo figlio, con dati separati), passa da uno all'altro, toglilo dall'elenco o spostalo nel cestino di Drive
- ✅ Le impostazioni del bimbo (sezione attiva, nome, sesso, data di nascita, medicine) sono salvate nella scheda `Impostazioni` del foglio, quindi valgono per chi lo condivide e restano separate tra un foglio e l'altro
