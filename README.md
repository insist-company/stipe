# STIPE — sito ufficiale

Tre pagine statiche in italiano, senza dipendenze, JavaScript, cookie o risorse esterne caricate dal sito. Il tema segue le preferenze chiare/scure del dispositivo.

Sito pubblicato: https://insist-company.github.io/stipe/

STIPE è disponibile su [App Store](https://apps.apple.com/app/id6821166747) e [Google Play](https://play.google.com/store/apps/details?id=com.danieleceglia.stipe) (pagine degli store verificate il 14 dicembre 2026).

## File

- `index.html`: Home con icona, nome, motto «Il prezzo delle cose, in tempo.», una breve introduzione e i due pulsanti «Scarica su App Store» e «Scarica su Google Play»; seguono la spiegazione dell’idea e l’origine del nome. Nel piè di pagina c’è il collegamento al sito INSIST.
- `supporto.html`: contatti (email e Instagram) e quattro FAQ.
- `privacy.html`: informativa per STIPE su iPhone e Android, con l’email di supporto nel contatto privacy.
- `style.css`: stile condiviso e layout responsive.
- `assets/`: icone STIPE e logo INSIST.

## Icona

L’icona ufficiale (variante 01 corretta, dicembre 2026) è in `assets/stipe-icon-v01.svg` e `assets/stipe-icon-v01.png`, copie esatte del pacchetto fornito dal proprietario; favicon e icona Apple sono ridimensionamenti del PNG.

Le tre pagine richiamano queste risorse:

- favicon vettoriale: `assets/stipe-icon-v01.svg`;
- favicon PNG: `assets/stipe-favicon-v01-32.png` (32×32) e `assets/stipe-favicon-v01-16.png` (16×16);
- icona Apple (`apple-touch-icon`): `assets/stipe-apple-touch-icon-v01.png` (180×180).

L’SVG è usato anche nell’intestazione delle tre pagine e al centro della Home; il PNG `stipe-icon-v01.png` è l’anteprima social della Home. Il file `assets/stipe-icon.png` è ancora pubblicato ma nessuna pagina lo richiama.

## Pubblicazione con GitHub Pages

La pubblicazione è già configurata: il repository pubblico `insist-company/stipe` pubblica con GitHub Pages dal ramo `main`, cartella `/` (radice), con HTTPS obbligatorio e senza dominio personalizzato. Ciò che arriva su `main` va online: non serve creare un nuovo repository né caricare i file a mano.

Documentazione GitHub: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Collegamenti ufficiali

- Sito INSIST.: https://insist-company.github.io/
- Applicazioni: https://insist-company.github.io/applicazioni/
- Sito STIPE: https://insist-company.github.io/stipe/
- Supporto: https://insist-company.github.io/stipe/supporto.html
- Privacy: https://insist-company.github.io/stipe/privacy.html
- App Store: https://apps.apple.com/app/id6821166747
- Google Play: https://play.google.com/store/apps/details?id=com.danieleceglia.stipe

## Anteprima locale

Apri `index.html` nel browser. I percorsi di pagine, stile e immagini sono relativi e funzionano anche senza server.

## Contenuti

L’email usata nelle pagine Supporto e Privacy è `insist.company26@gmail.com`.

## Collaudo pubblico — 14 dicembre 2026

Esito positivo:

- pagine pubblicate identiche byte per byte ai commit;
- indirizzi con risposta 200;
- collegamenti agli store presenti e raggiungibili;
- 0 pixel di differenza rispetto alle anteprime approvate, alle larghezze di 1440 e 390 px.

Le prove di resa sono state fatte con WebKit su Mac. **Mancano ancora le prove su dispositivi reali** (iPhone, iPad e Android). Il collaudo non riporta prove di zoom e tema chiaro.

## Migrazione — 24 ottobre 2026

Copia del sito pubblicata in `insist-company/stipe`, con storico originale conservato. Per la continuità, il sito precedente `https://d7hshvk744-ai.github.io/stipe/` non è stato spento: il 14 dicembre 2026 risponde ancora, con la versione precedente delle pagine. Il sito istituzionale INSIST e il codice iOS sono separati e non modificati.

## Verifica separata: App Store Connect

Al momento della migrazione i riferimenti in App Store Connect non erano aggiornati. Il loro stato attuale non è verificato. I valori attesi sono l’indirizzo di Supporto nel campo Support URL e quello di Privacy nel campo Privacy Policy URL.

Restano da completare il collaudo mobile, zoom e tema chiaro prima del cambio dei riferimenti esterni.
