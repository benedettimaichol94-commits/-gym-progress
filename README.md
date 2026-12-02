# Gym Progress 0.14

Diario di allenamento in italiano, utilizzabile come app web e compilabile per Android tramite Capacitor e GitHub Actions.

## Novità 0.14
- Riepilogo obbligatorio al termine di ogni sessione: nessun salvataggio automatico prima della conferma.
- Dal riepilogo puoi recuperare gli esercizi saltati, svolgere quelli non ancora eseguiti e modificare quelli già completati.
- Quando riapri un esercizio completato, ritrovi i valori delle serie già registrate.
- Il salvataggio finale conserva l'ordine della scheda, le note e gli esercizi saltati.
- Cache del service worker aggiornata per evitare di continuare a servire la vecchia versione.

## Compilazione Android
Segui `ISTRUZIONI-GITHUB.txt`. Il workflow in `.github/workflows/build-android-apk.yml` genera un APK debug scaricabile dagli artifact di GitHub Actions.

## Dati
I dati sono salvati localmente sul dispositivo. Esporta un backup dall'app prima di aggiornare o reinstallare. La compilazione del progetto non sostituisce un test sul dispositivo Android.
