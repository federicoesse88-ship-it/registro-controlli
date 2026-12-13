REGISTRO CONTROLLI — prima versione installabile (PWA)

CONTENUTO
- index.html: applicazione con Firebase Auth anonimo e Cloud Firestore.
- manifest.json e sw.js: installazione come app dal browser e cache base.

FUNZIONI
- Mese preimpostato al mese corrente.
- Zone/giri gestibili.
- Vie aggiungibili e modificabili.
- Due visite semestrali VL per via.
- Manutenzioni M variabili per via, con scadenze.
- FATTO con selezione operatore e data modificabile, senza ora.
- Annullamento del completamento.
- Gestione operatori: aggiungi, modifica, elimina; il nome storico resta nei controlli già completati.
- Sincronizzazione tramite Firestore.

IMPORTANTE
Questa è una PWA, non un APK Android nativo. Per installarla, pubblicare questa cartella su Firebase Hosting (o altro hosting HTTPS) e aprire il link da Chrome Android; poi menu ⋮ > Installa app/Aggiungi a schermata Home.
La cartella non può funzionare da file locale: i moduli Firebase richiedono HTTPS o localhost.

Firebase
Il progetto configurato è registro-controlli. Abilitare Authentication > Anonymous.
Attenzione alle regole Firestore: la regola temporanea `request.auth != null` permette a chiunque di creare un account anonimo e leggere/scrivere tutti i dati. Prima dell'uso con dati reali, restringere l'accesso (ad esempio con un meccanismo di invito/allowlist). Non usare regole aperte per produzione.

Dati iniziali
Non sono stati inseriti indirizzi, zone o nominativi perché non sono stati forniti. Inserirli dall'app.
