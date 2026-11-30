# Espresso Study: landing page (v4, pre-pubblicazione)

Landing statica, mobile first, in arabo (da destra a sinistra), inglese e francese. WhatsApp è il canale di conversione principale.

## File

- `index.html`: la pagina (HTML, CSS e JS inline, nessun build).
- `privacy.html`, `cookie-policy.html`: bozze delle informative, con i campi da completare evidenziati in giallo `[TO COMPLETE: …]`.
- `assets/fonts/`: font ospitati sul sito (licenza SIL OFL), nessuna richiesta a Google Fonts.
- `assets/logos/`: loghi ufficiali dei partner forniti da Espresso Study (UNIVPM, inlingua Ancona, eCapital).
- `assets/peeps/`, `assets/italy/`: illustrazioni. `tools/`: script per rigenerarle.

## Struttura della pagina (v4)

1. Hero con specializzazione arabofona, headline, quiz di 60 secondi, WhatsApp e KPI
2. Servizi (7 schede, ognuna con il proprio messaggio WhatsApp)
3. Perché Espresso Study (4 vantaggi)
4. Studenti reali: testimonianze e video (nascosta se non c'è contenuto reale)
5. Il percorso in 4 tappe
6. Formule di accompagnamento, senza prezzi, con richiesta di proposta personalizzata; "Study in Italy Support" è evidenziata come consigliata
7. Perché l'Italia (versione breve)
8. Partner e riconoscimenti
9. Rassegna stampa
10. FAQ e CTA finale WhatsApp
11. Footer

Il resto della pagina (servizi, vantaggi, percorso, formule, Italia, FAQ) si modifica negli array `SERVICES`, `WHY`, `ROAD`, `OPTIONS`, `ITALY`, `FAQ` dello script.

## Aggiornare i contenuti (inizio dello `<script>` in `index.html`)

Tutto si modifica nel blocco **EDITABLE CONTENT**, senza toccare la logica:

| Costante | Cosa contiene |
|---|---|
| `DRAFT` | `true`: mostra i segnaposto e la barra gialla. **Mettere `false` prima di pubblicare**: i segnaposto spariscono e le sezioni vuote si nascondono. |
| `TESTIMONIALS` | Foto (`assets/testimonials/…`), nome, paese, corso, università, commento. Solo testimonianze reali e autorizzate. Le voci con `placeholder:true` non vengono mai pubblicate. |
| `VIDEOS` | Fino a 3 video: incollare l'ID di 11 caratteri (`youtube.com/watch?v=ID`) e il titolo. |
| `OUTLETS`, `NEWS` | Testate e articoli. `logo`: percorso di un logo ufficiale autorizzato, altrimenti si vede il nome della testata. |
| `PARTNERS` | UNIVPM, inlingua, eCapital, con tipo di rapporto (`agreement`, `language`, `award`). Si aggiungono altre voci con lo stesso formato. |
| `LOCAL_PARTNERS` | Agenzie locali con accordo attivo. Non sono mostrate in pagina; restano per future pagine dedicate ai singoli paesi. |

Numero WhatsApp: costante `WA` (`393275990381`).

## Privacy

- **Microsoft Clarity** (`zj6ykwuqsd`) e **Google Tag Manager** (`GTM-PSGD7DTX`) vengono caricati **solo dopo il consenso** dato nel banner o in "Privacy settings". Prima del consenso Google Consent Mode v2 è impostato su "denied" (script nell'`<head>`).
- Categorie: Statistiche (Clarity + tag di analisi in GTM), Marketing (tag pubblicitari in GTM), YouTube. In GTM ogni tag va legato al consenso giusto (`analytics_storage` per le statistiche, `ad_storage` per il marketing).
- Eventi inviati al `dataLayer` per GTM: `whatsapp_click` (con `wa_location`), `quiz_start`, `quiz_complete` (con le risposte), tutti con `page_language`.
- Nel browser vengono salvate la lingua (`es_lang`) e le scelte privacy (`es_consent`, versione 2).
- I video YouTube si caricano solo dopo un clic e il consenso, da `youtube-nocookie.com`. Le anteprime vengono da Google solo dopo il consenso.
- "Privacy settings" nel footer apre la finestra per dare o revocare il consenso.

## Link per le campagne

`?c=dz`, `?c=kw`, `?c=il` aprono la pagina in arabo; `?lang=en|ar|fr` forza la lingua.

## Prima di pubblicare

1. Mettere `DRAFT = false`.
2. Inserire testimonianze, ID dei video ed eventuali loghi ufficiali.
3. Completare i campi `[TO COMPLETE]` di privacy e cookie policy e farli verificare da un consulente; servono anche le versioni in arabo e francese.
4. Verificare i KPI (500+, 12+, 20+) con i dati del report istituzionale 2026 (120+ studenti supportati nel 2026).
