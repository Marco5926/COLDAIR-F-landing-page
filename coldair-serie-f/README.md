# COLDAIR SERIE F — Principi di Funzionamento

Scheda tecnica interattiva del raffrescatore adiabatico evaporativo **COLDAIR SERIE F** di Impresind, con doppia filtrazione G4+F9 e ventilazione centrifuga.

La scheda illustra il principio di funzionamento, gli elementi tecnici, le prestazioni chiave, la gamma modelli e i settori di applicazione.

---

## 📄 Contenuto del repository

```
coldair-serie-f/
├── index.html                       → scheda tecnica (pagina web, pronta per GitHub Pages)
├── docs/
│   └── ColdAir_SerieF_Scheda.docx   → versione Word (A4, stampabile)
├── README.md
├── NOTICE
└── .gitignore
```

---

## 👀 Come visualizzare la scheda

**In locale:** scarica il repository e apri `index.html` con un qualsiasi browser. È un file autonomo (HTML + CSS inline, font caricati da Google Fonts), non richiede installazioni né dipendenze.

**Online con GitHub Pages:** vedi sotto.

---

## 🚀 Pubblicare con GitHub Pages

1. Carica il repository su GitHub.
2. Vai in **Settings → Pages**.
3. Alla voce *Build and deployment → Source* seleziona **Deploy from a branch**.
4. Scegli il branch `main` e la cartella `/ (root)`, poi **Save**.
5. Dopo qualche minuto la scheda sarà online all'indirizzo:
   `https://<tuo-utente>.github.io/<nome-repo>/`

Poiché il file si chiama `index.html`, viene servito automaticamente come pagina principale.

---

## 🧩 Incorporare la scheda in WordPress

Tre opzioni, dalla più semplice alla più integrata:

- **iframe (consigliata per uso una tantum):** dopo aver pubblicato la pagina su GitHub Pages, inseriscila in WordPress con un blocco *HTML personalizzato*:
  ```html
  <iframe src="https://<tuo-utente>.github.io/<nome-repo>/"
          style="width:100%; height:4200px; border:0;"></iframe>
  ```
  Lo stile resta isolato dal tema. Regola l'altezza in base al contenuto.

- **Blocco HTML di Gutenberg:** copia il contenuto di `index.html` (dallo `<style>` fino al `</div>` finale) in un blocco *HTML personalizzato*. Conviene racchiudere tutto in un wrapper `<div class="coldair-sheet">` e prefissare le regole CSS per evitare conflitti con il tema.

- **Blocco riutilizzabile / shortcode:** per riusare lo stesso layout su più prodotti.

---

## ✏️ Modificare i contenuti

- **Pagina web:** tutto il markup e lo stile sono dentro `index.html`. I colori sono gestiti tramite variabili CSS in `:root` (cerca `--green`, `--dark`, ecc.).
- **Documento Word:** apri `docs/ColdAir_SerieF_Scheda.docx` con Microsoft Word, LibreOffice o Google Docs. Font Arial, formato A4.

---

## 📌 Nota sui dati

I dati tecnici riportati (portate, capacità frigorifere, classi di filtrazione, ecc.) sono **indicativi**. Fare sempre riferimento alle schede tecniche ufficiali Impresind per le specifiche aggiornate.

---

## © Copyright

Contenuti e marchio **COLDAIR** e **Impresind** sono di proprietà di Impresind.
Materiale a uso interno/commerciale. Vedi il file [`NOTICE`](./NOTICE).
