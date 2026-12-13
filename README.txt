REGISTRO CONTROLLI - nuova versione

PWA installabile da Chrome Android tramite GitHub Pages.

La nuova versione usa collezioni Firestore separate: streets_v2, operators_v2, zones_v2, history_v2 e appMeta_v2. I dati precedenti nelle collezioni streets/operators/zones non vengono letti né cancellati.

Funzioni: elenco vie ricercabile e alfabetico, categorie colorate, modifica/eliminazione vie, gestione operatori e zone, controlli VL/M, sanificazione fossa annuale disattivabile per via, archivio completamenti, esportazione storico annuale in foglio compatibile Excel.

NOTA: prima dell'uso reale, restringere le regole Firestore. Le regole temporanee request.auth != null permettono a chiunque di autenticarsi anonimamente e accedere ai dati.
