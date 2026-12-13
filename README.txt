REGISTRO CONTROLLI - versione con gestione categorie

Caricamento su GitHub Pages: estrai lo ZIP e carica nella cartella principale del repository i quattro file index.html, manifest.json, sw.js e README.txt, sostituendo quelli esistenti.

Funzioni: elenco vie ricercabile e alfabetico, modifica/eliminazione vie, gestione categorie (aggiunta, rinomina, modifica colore e cancellazione protetta se in uso), gestione operatori e zone/giri, controlli VL/M, sanificazione fossa annuale disattivabile per via, archivio completamenti ed esportazione storico annuale in Excel.

Firebase: usa le collezioni separate streets_v2, operators_v2, zones_v2, categories_v2, history_v2 e appMeta_v2. I dati precedenti nelle collezioni senza suffisso _v2 non vengono letti né cancellati. Le categorie standard vengono create automaticamente al primo avvio se categories_v2 è vuota.

IMPORTANTE: prima dell'uso reale configura regole Firestore sicure. L'accesso anonimo non equivale a protezione dei dati: regole permissive possono consentire accessi non autorizzati.
