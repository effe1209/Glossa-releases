<div align="center">

<img src="assets/app-icon.png" alt="Icona di Glossa" width="128" height="128">

# Glossa

**Leggi PDF e libri, annotali, scrivi note in Markdown e documenti in Typst. Un'unica app nativa per Mac.**

[**Sito di Glossa**](https://prova-sito-nuovo.glossa-9ep.pages.dev) · [**Scarica l'ultima versione**](https://github.com/effe1209/Glossa-releases/releases/latest)

</div>

---

Questo repository contiene **solo i file da scaricare** di Glossa per Mac e le note di ogni versione. Guide, esempi e novità sono sul [sito](https://prova-sito-nuovo.glossa-9ep.pages.dev).

## Cos'è Glossa

Glossa è un'app nativa per macOS pensata per chi lavora sui documenti: leggi un articolo o un libro, segni i passaggi importanti e scrivi le tue note accanto, senza cambiare app. PDF, libri EPUB, note Markdown e documenti Typst si aprono nelle stesse schede e finestre, e ogni strumento resta nascosto finché non ti serve.

### PDF
- Lettura a pagina singola, continua o affiancata, con indice, miniature, segnalibri e ricerca. Si aprono anche i PDF protetti da password.
- Evidenziazioni, sottolineature, barrature, commenti, caselle di testo, forme, frecce e penna. Sono annotazioni PDF standard, quindi le vedono anche gli altri lettori.
- Gestione delle pagine: inserisci, elimina, duplica, ruota, riordina, ritaglia ed estrai.
- Strumenti: unisci, dividi, comprimi in tre livelli, esporta le pagine come immagini, crea un PDF da immagini.
- Moduli compilabili, anche in automatico con i tuoi dati, e firma disegnata (un'immagine, non una firma digitale crittografica).
- Riconoscimento del testo (OCR) sulle pagine scansionate, per cercarlo e selezionarlo.
- Pannello con tutte le annotazioni, filtrabili, ed esportazione in Markdown.

### Libri EPUB
- Pagine regolabili (carattere, dimensione, margini, temi chiaro, seppia e scuro), indice, segnalibri e ricerca in tutto il libro.
- Evidenziazioni e note, esportabili in Markdown. Lettura ad alta voce con le voci del Mac, anche offline.
- Note a piè di pagina, formule, testo da destra a sinistra e testo verticale cinese e giapponese.

### Note in Markdown
- Anteprima mentre scrivi: la formattazione si vede subito e la sintassi compare solo dove stai scrivendo. Disponibile anche la vista affiancata.
- Tabelle, formule LaTeX, diagrammi Mermaid, callout, wiki-link tra note e commenti.
- Esportazione in PDF, HTML e Word.

### Documenti Typst
- Editor con compilazione integrata e anteprima, progetti, pacchetti, font e modelli.
- Esportazione in PDF e PDF/A.

### Anche su iPad
Glossa ha anche una versione per iPad con Apple Pencil: lettore PDF e annotazioni a mano, quaderni con livelli, penne salvate, lazo, righello, caselle di testo, note audio collegate al documento, EPUB, Markdown e Typst. I PDF annotati su iPad si riaprono sul Mac con tutti i segni, e viceversa; sul Mac si riascoltano anche le note audio. La versione per iPad per ora non è distribuita.

## Scarica e installa

1. Scarica l'ultimo `Glossa-<versione>.dmg` dalla pagina [Releases](https://github.com/effe1209/Glossa-releases/releases/latest).
2. Apri il file `.dmg` e trascina Glossa in **Applicazioni**.

**Requisiti:** macOS 15 (Sequoia) o successivo. Su macOS 26 Glossa ha l'aspetto Liquid Glass, su macOS 15 un aspetto smerigliato.

### La prima apertura

Glossa è firmata in locale e **non è notarizzata da Apple** (non c'è un account sviluppatore a pagamento dietro). Per questo la prima volta macOS la blocca, con un messaggio che dice che Apple non può verificarla. È normale e l'app non è danneggiata. Per aprirla:

1. Apri Glossa una volta e chiudi il messaggio con **Fine** (non scegliere «Sposta nel Cestino»).
2. Apri **Impostazioni di Sistema ▸ Privacy e sicurezza** e scorri fino alla sezione Sicurezza: c'è scritto che «Glossa» è stata bloccata.
3. Fai clic su **Apri comunque**, conferma con la password o con Touch ID e riapri Glossa. Da quel momento si apre normalmente.

In alternativa, dal Terminale togli il segno di quarantena all'app scaricata:

```bash
xattr -dr com.apple.quarantine /Applications/Glossa.app
```

### Controllare il file scaricato

Ogni versione ha accanto un file `.sha256` con l'impronta del `.dmg`. Per confrontarla:

```bash
shasum -a 256 ~/Downloads/Glossa-<versione>.dmg
```

Il risultato deve coincidere con il contenuto del file `.sha256`.

## Licenza e attribuzioni

Glossa deriva da [PageFlow](https://github.com/pinchen147/PageFlow) di Pin Chen, distribuito con licenza Apache 2.0, e ne continua lo sviluppo come progetto indipendente. Il testo della licenza è in [LICENSE](LICENSE). I componenti open source usati da Glossa e le loro licenze sono elencati in [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md).
