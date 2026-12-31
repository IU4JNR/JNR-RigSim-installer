# JNR RigSim

![JNR RigSim](icona.png)

Radio virtuale per allenarsi ai contest in CW, di IU4JNR. Windows 10/11 a 64 bit.

Si presenta ai log come un SunSDR2DX via TCI, con due ricevitori e due flussi IQ, e simula una banda in contest (CQ WW CW, CQ WPX CW, CQ Bande Basse Italia e 40/80) con propagazione ricavata dai dati NOAA. Nulla va in aria.

**[Scarica JNR RigSim V0.15](https://github.com/IU4JNR/JNR-RigSim-installer/releases/download/V0.15/JNR_RigSim_V0.15.exe)** (circa 52 MB)

Tutte le versioni sono nelle [Release](https://github.com/IU4JNR/JNR-RigSim-installer/releases). Impronta SHA-256 della V0.15: `15886fbe40d2cb73f33f1849d537a42a27110073355f21fe8a3c5913ab9bdef9`

Chi ha già JNR RigSim può aggiornarlo dalla barra superiore, con il tasto **Update** (nelle versioni 0.9 e 0.10 si chiama **Aggiorna ora**).

## Come si usa

1. Apri il file scaricato: installa il programma e crea l'icona sul desktop. Non servono diritti di amministratore.
2. Il programma non è firmato: se compare SmartScreen, scegli "Ulteriori informazioni" e poi "Esegui comunque".
3. Nel log scegli SunSDR/TCI, indirizzo `127.0.0.1`, porta `50001`. ExpertSDR3 deve essere chiuso o su un'altra porta.
4. Usa un log di prova: i QSO non sono veri.

Il programma scarica da solo i dati da NOAA SWPC, Super Check Partial e country-files.com. Si toglie da Impostazioni di Windows, App installate.

## Componenti di terze parti

Python (PSF), Qt e PySide6 (LGPL v3), NumPy (BSD), websockets (BSD), hidapi (BSD), PyInstaller (GPL con eccezione per i programmi distribuiti), Inno Setup (licenza Inno Setup).
