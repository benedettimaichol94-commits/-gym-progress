GYM PROGRESS - VERSIONE 0.12 (Android / Capacitor)

Funzioni mantenute dalla versione 0.11:
- Creazione libera delle giornate e degli esercizi.
- Programmazione di serie e ripetizioni previste.
- Intensità: cedimento tecnico oppure RIR 0/1.
- Carico abituale e promemoria per aumentare il carico.
- Sequenza automatica delle giornate.
- Note per allenamento, storico, report, peso corporeo ed esportazione backup.
- Foto e video caricabili dal telefono.
- Esercizi saltati recuperabili prima di terminare la sessione.

NOVITA' 0.12:
- Backup esportabile e ripristino da file JSON direttamente dall’app.
- Le note dell'allenamento si salvano automaticamente mentre scrivi.
- La sessione in corso e le note vengono conservate localmente: se chiudi o ricarichi l'app, dalla panoramica puoi riprendere la sessione.
- Ricerca automatica di immagini dimostrative tramite Wikimedia Commons, con indicazione dell'autore/licenza quando fornita dalla fonte.
- L'immagine proposta è modificabile: controlla sempre che rappresenti l'esercizio corretto e sostituiscila se necessario.

DATI E BACKUP:
I dati sono salvati localmente sul dispositivo. Prima di installare una nuova versione, esporta un backup dall'app. Non disinstallare l'app o cancellarne i dati prima del backup.

BUILD APK:
Il workflow GitHub Actions presente in .github/workflows/build-android-apk.yml compila l'APK debug. Carica questo progetto in un repository GitHub e avvia Actions > Build Gym Progress Android APK > Run workflow. L'APK sarà disponibile come artifact "Gym-Progress-Android-APK".
