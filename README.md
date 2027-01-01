# JNR RigSim

[English](#english)

![JNR RigSim](icona.png)

Radio virtuale per allenarsi ai contest in CW e RTTY, di IU4JNR. Windows 10/11 a 64 bit.

Si presenta ai log come un SunSDR2DX via TCI, con due ricevitori e due flussi IQ, e simula una banda in contest (CQ WW CW, CQ WPX CW, CQ Bande Basse Italia, 40/80, ARRL RTTY Roundup e CQ WPX RTTY) con propagazione calcolata da VOACAP. In italiano e in inglese. Nulla va in aria.

**[Scarica JNR RigSim V0.18](https://github.com/IU4JNR/JNR-RigSim-installer/releases/download/V0.18/JNR_RigSim_V0.18.exe)** (circa 53 MB)

Tutte le versioni sono nelle [Release](https://github.com/IU4JNR/JNR-RigSim-installer/releases). Impronta SHA-256 della V0.18: `55a378373956edb4a2947e3cb30fc2bfe604bfb3586f52485f3816953fd2d414`

Chi ha già JNR RigSim può aggiornarlo dalla barra superiore, con il tasto **Update** (nelle versioni 0.9 e 0.10 si chiama **Aggiorna ora**).

## Come si usa

1. Apri il file scaricato: installa il programma e crea l'icona sul desktop. Non servono diritti di amministratore.
2. Il programma non è firmato: se compare SmartScreen, scegli "Ulteriori informazioni" e poi "Esegui comunque".
3. Nel log scegli SunSDR/TCI, indirizzo `127.0.0.1`, porta `50001`. ExpertSDR3 deve essere chiuso o su un'altra porta.
4. Usa un log di prova: i QSO non sono veri.

La guida completa è nel programma, menu Aiuto (F1). Il programma scarica da solo i dati da NOAA SWPC, Super Check Partial e country-files.com. Si toglie da Impostazioni di Windows, App installate.

## English

Virtual radio for CW and RTTY contest practice, by IU4JNR. Windows 10/11, 64 bit. Logs see it as a SunSDR2DX over TCI, with two receivers and two IQ streams. It simulates a contest band (CQ WW CW, CQ WPX CW, two Italian contests, ARRL RTTY Roundup and CQ WPX RTTY) with propagation calculated by VOACAP. Nothing goes on the air.

**[Download JNR RigSim V0.18](https://github.com/IU4JNR/JNR-RigSim-installer/releases/download/V0.18/JNR_RigSim_V0.18.exe)** (about 53 MB)

1. Open the file, choose English and install. No administrator rights needed.
2. The program is not signed: if SmartScreen appears, choose "More info", then "Run anyway".
3. In your log choose SunSDR/TCI, address `127.0.0.1`, port `50001`. ExpertSDR3 must be closed or on another port.
4. Use a test log: the QSOs are not real. The full guide is in the program, Help menu (F1).

## Componenti di terze parti / Third-party components

Python (PSF), Qt e PySide6 (LGPL v3), NumPy (BSD), websockets (BSD), hidapi (BSD), PyInstaller (GPL con eccezione per i programmi distribuiti), Inno Setup (licenza Inno Setup), VOACAP di NTIA/ITS nella versione voacapl di J. Watson (senza vincoli di copyright, CC0).
