# JNR RigSim - installer

Radio virtuale per allenarsi ai contest in CW, di IU4JNR. Windows 10/11 a 64 bit.

Si presenta ai log come un SunSDR2DX via TCI, con due ricevitori e due flussi IQ, e simula una banda in contest (CQ WW CW e CQ WPX CW) con propagazione ricavata dai dati NOAA. Nulla va in aria.

**[Scarica JNR RigSim V0.10](https://github.com/IU4JNR/JNR-RigSim-installer/releases/download/V0.10/JNR_RigSim_V0.10.exe)** (circa 74 MB)

Tutte le versioni sono nelle [Release](https://github.com/IU4JNR/JNR-RigSim-installer/releases). Impronta SHA-256 della V0.10: `d52601ad74537acc344b5a2609cafc1d9027d99835ebfea8037cdec12c157837`

Chi ha già JNR RigSim dalla V0.9 in poi può premere **Aggiorna ora** nella barra superiore.

## Come si usa

1. Apri `JNR_RigSim_V….exe`: è un solo file, senza installazione. L'avvio richiede qualche secondo.
2. Il programma non è firmato: se compare SmartScreen, scegli "Ulteriori informazioni" e poi "Esegui comunque".
3. Nel log scegli SunSDR/TCI, indirizzo `127.0.0.1`, porta `50001`. ExpertSDR3 deve essere chiuso o su un'altra porta.
4. Usa un log di prova: i QSO non sono veri.

Il programma scarica da solo i dati da NOAA SWPC, Super Check Partial e country-files.com.

## Componenti di terze parti

Python (PSF), Qt e PySide6 (LGPL v3), NumPy (BSD), websockets (BSD), hidapi (BSD), PyInstaller (GPL con eccezione per i programmi distribuiti).
