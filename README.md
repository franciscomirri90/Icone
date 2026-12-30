# Icone

Icone pubbliche per le applicazioni di Francisco (Google Apps Script e HTML).
Il repo è pubblico apposta: Apps Script accetta come favicon solo l'URL pubblico di un'immagine.

## Struttura
Una cartella per app.

### consumi/ (App Consumi)
- `consumi-icon.svg`: icona completa (C a quattro colori: corrente, gas, acqua, spazzatura, su fondo blu scuro)
- `consumi-mark.svg`: solo il simbolo, senza fondo
- `consumi-icon-32.png`, `-64.png`, `-192.png`, `-512.png`: PNG ricavati dall'SVG
- `favicon.ico`: 16, 32, 48 e 64 px
- `consumi-favicon-32.png`, `consumi-favicon-64.png`: solo la C, senza fondo e con poco margine, per la scheda del browser (sta in riga con le icone delle altre schede)

Uso in Apps Script (`Code.gs`):

```js
const ICONA_URL = 'https://raw.githubusercontent.com/franciscomirri90/Icone/main/consumi/consumi-favicon-64.png';
// doGet: HtmlService.createTemplateFromFile('Index').evaluate().setFaviconUrl(ICONA_URL)
```

### babysitter/ (Babysitter Leo)
- `babysitter-icon.svg`: icona completa (muso di leoncino con la criniera arancio, su fondo blu notte come l'app)
- `babysitter-mark.svg`: solo il leoncino, senza fondo
- `babysitter-icon-32.png`, `-64.png`, `-192.png`, `-512.png`: PNG ricavati dall'SVG
- `favicon.ico`: 16, 32, 48 e 64 px
- `babysitter-favicon-32.png`, `babysitter-favicon-64.png`: solo il leoncino, senza fondo, per la scheda del browser

Uso in Apps Script (`Code.gs` di App-Babysitter):

```js
const ICONA_URL = 'https://raw.githubusercontent.com/franciscomirri90/Icone/main/babysitter/babysitter-favicon-64.png';
// doGet: .setFaviconUrl(ICONA_URL) sulla pagina dell'app e su quella degli errori
```

### soldi/ (SOLDI, budget personale)
- `soldi-icon.svg`: icona completa (simbolo dell'euro: arco verde del disponibile, barre blu e corallo come
  "In arrivo" e "Ancora da spendere" nell'app, su fondo grafite come l'app)
- `soldi-mark.svg`: solo il simbolo, senza fondo
- `soldi-icon-32.png`, `-64.png`, `-192.png`, `-512.png`: PNG ricavati dall'SVG
- `favicon.ico`: 16, 32, 48 e 64 px
- `soldi-favicon-32.png`, `soldi-favicon-64.png`: solo il simbolo, senza fondo, per la scheda del browser

Uso in Apps Script (`Code.gs` di AppCasa_Soldi):

```js
var ICONA_URL = 'https://raw.githubusercontent.com/franciscomirri90/Icone/main/soldi/soldi-favicon-64.png';
// doGet: .setFaviconUrl(ICONA_URL)
```

### colloqui/ (Colloqui 1 a 1)
- `colloqui-icon.svg`: icona completa (due fumetti affiancati, blu e verde, ognuno con un 1: il colloquio 1 a 1, su fondo grafite come l'app)
- `colloqui-mark.svg`: solo i due fumetti, senza fondo
- `colloqui-icon-32.png`, `-64.png`, `-192.png`, `-512.png`: PNG ricavati dall'SVG
- `favicon.ico`: 16, 32, 48 e 64 px
- `colloqui-favicon-32.png`, `colloqui-favicon-64.png`: solo i fumetti, senza fondo, per la scheda del browser

Uso nell'HTML (app Tipo B, nel `<head>` di `src/Colloqui_1a1_VNN.html` di App-Colloqui1a1):

```html
<link rel="icon" type="image/png" href="https://raw.githubusercontent.com/franciscomirri90/Icone/main/colloqui/colloqui-favicon-64.png">
```


### recapftc/ (Recap FTC)
- `recapftc-icon.svg`: icona completa (scheda chiara con la tabella FTC a tre righe colorate: blu dei dati, viola del TAC, verde dello stato, su fondo viola notte come l'app)
- `recapftc-mark.svg`: solo la scheda, con bordo scuro e senza fondo
- `recapftc-icon-32.png`, `-64.png`, `-192.png`, `-512.png`: PNG ricavati dall'SVG
- `favicon.ico`: 16, 32, 48 e 64 px
- `recapftc-favicon-32.png`, `recapftc-favicon-64.png`: solo la scheda, senza fondo, per la scheda del browser

Uso nell'HTML (app Tipo B, nel `<head>` di `src/Recap_FTC_VNN.html` di AppLavoro-ReportFTC):

```html
<link rel="icon" type="image/png" href="https://raw.githubusercontent.com/franciscomirri90/Icone/main/recapftc/recapftc-favicon-64.png">
```

### recapsupervisor/ (Recap Supervisor)
- `recapsupervisor-icon.svg`: icona completa (cartellina con l'ordine del giorno: due punti spuntati in verde e uno aperto, fermaglio viola come l'accento dell'app, e due avatar per i due supervisor, su fondo blu notte come il tema scuro dell'app)
- `recapsupervisor-mark.svg`: solo cartellina e avatar, con bordo scuro e senza fondo
- `recapsupervisor-icon-32.png`, `-64.png`, `-192.png`, `-512.png`: PNG ricavati dall'SVG
- `favicon.ico`: 16, 32, 48 e 64 px
- `recapsupervisor-favicon-32.png`, `recapsupervisor-favicon-64.png`: solo cartellina e avatar, senza fondo, per la scheda del browser

Dalla V22 anche il logo in testata dell'app è `recapsupervisor-icon.svg`, resa a 160 px e incorporata nell'HTML come data URI.

Uso nell'HTML (app Tipo B, nel `<head>` di `src/Recap_Supervisor_VN.html` di AppLavoro-RecapSupervisor, dalla V20):

```html
<link rel="icon" type="image/png" href="https://raw.githubusercontent.com/franciscomirri90/Icone/main/recapsupervisor/recapsupervisor-favicon-64.png">
```

### eventioutlook/ (Eventi Outlook)
- `eventioutlook-icon.svg`: icona completa (foglio di calendario con gli anelli, la piega di una busta, cioè la mail che crea l'evento, e una riga d'agenda con l'evento arancio, su fondo cobalto come l'app)
- `eventioutlook-mark.svg`: solo il foglio, con bordo scuro e senza fondo
- `eventioutlook-icon-32.png`, `-64.png`, `-192.png`, `-512.png`: PNG ricavati dall'SVG
- `favicon.ico`: 16, 32, 48 e 64 px
- `eventioutlook-favicon-32.png`, `eventioutlook-favicon-64.png`: solo il foglio, senza fondo, per la scheda del browser

Anche il logo in testata dell'app è `eventioutlook-icon.svg`, incorporata nell'HTML.

Uso in Apps Script (`Code.gs` di AppLavoro-EventiOutlook, dalla v1.1.0):

```js
const ICONA_URL = 'https://raw.githubusercontent.com/franciscomirri90/Icone/main/eventioutlook/eventioutlook-favicon-64.png';
// doGet: .setFaviconUrl(ICONA_URL)
```

### controllogestione/ (Controllo di Gestione)
- `controllogestione-icon.svg`: icona completa (tre colonne crescenti divise tra ore su ticket, azzurro, e non su ticket, viola, come nei grafici dell'app, con un orologio, su fondo blu notte)
- `controllogestione-mark.svg`: solo colonne e orologio, senza fondo
- `controllogestione-icon-32.png`, `-64.png`, `-192.png`, `-512.png`: PNG ricavati dall'SVG
- `favicon.ico`: 16, 32, 48 e 64 px
- `controllogestione-favicon-32.png`, `controllogestione-favicon-64.png`: solo colonne e orologio, senza fondo, per la scheda del browser

Uso nell'HTML (app Tipo B, AppLavoro-ControlloDiGestione, dalla V85): logo in testata e nel PDF (`-icon-192.png`) e icona
della scheda (`-favicon-64.png`) sono incorporati nel file, non letti da questo indirizzo.

Non rinominare né spostare i file usati dalle app: l'URL è scritto nel loro codice.
