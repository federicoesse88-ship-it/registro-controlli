REGISTRO CONTROLLI - versione aggiornata

File: index.html, manifest.json, sw.js.
PWA installabile da Chrome Android tramite GitHub Pages.

Mantiene le collezioni Firestore v2 già usate:
streets_v2, operators_v2, zones_v2, history_v2 e appMeta_v2.

Le categorie sono salvate in appMeta_v2/categories. Le nuove proprietà delle vie
vengono salvate nello stesso documento streets_v2. Le lavorazioni straordinarie
sono una tantum; batterie allarme ed emergenza hanno rispettivamente rinnovo a
24 e 36 mesi. VL, manutenzioni M e sanificazione sono annuali. Le scadenze sono
visualizzate per mese/anno.

Prima dell'uso reale, restringere le regole Firestore: le regole temporanee
request.auth != null permettono a chiunque di autenticarsi anonimamente e
accedere ai dati. Eseguire un backup Firestore prima della pubblicazione.
