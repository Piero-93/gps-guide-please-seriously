---
title: Age of Empires II su Linux
description: The Conquerors con UserPatch 1.5 a risoluzione piena su Linux, con Lutris e gamescope
autori: [Piero-93]
difficolta: intermedio
tempo: 45 minuti
ultima_verifica: 2026-12
---

## Cosa otterrai

Age of Empires II: The Conquerors, la versione originale del 2000, a tutto schermo alla risoluzione del tuo
monitor, avviabile da Lutris e da Steam. Con [UserPatch 1.5](https://userpatch.aiscripters.net/) hai le
risoluzioni larghe e molte correzioni.

!!! tip "Hai la Definitive Edition su Steam?"
    Allora non ti serve questa guida: la Definitive Edition si avvia da Steam con Proton. Come va, lo
    racconta chi l'ha provata su [ProtonDB](https://www.protondb.com/).

Provata su CachyOS con niri (Wayland) e una scheda video Intel integrata.

## Cosa ti serve

- Aver fatto la guida [Giochi per Windows su Linux con Lutris](../giochi-windows-su-linux/index.md).
- La tua copia di Age of Empires II e dell'espansione The Conquerors, aggiornata alla versione 1.0c.
- [UserPatch 1.5](https://userpatch.aiscripters.net/).
- [cnc-ddraw](https://github.com/FunkyFr3sh/cnc-ddraw/releases): rende affidabile la grafica DirectDraw
  dei giochi di quegli anni sui sistemi moderni.
- gamescope:

    === "Arch, CachyOS"

        ```
        sudo pacman -S gamescope
        ```

    === "Fedora"

        ```
        sudo dnf install gamescope
        ```

## Perché serve gamescope

Sotto Wayland (niri, GNOME, KDE Plasma recenti), Wine non riesce a cambiare davvero la risoluzione dello
schermo, e i giochi DirectDraw come questo ne soffrono: partita nera, interfaccia senza grafica, lampeggi
neri. Gamescope dà al gioco uno schermo tutto suo e risolve.

## I passi

### Installare il gioco

1. Installa il gioco, poi The Conquerors, in un prefisso Wine come spiega la [guida di
   base](../giochi-windows-su-linux/index.md), poi la patch 1.0c. Il gioco finisce in
   `C:\Program Files (x86)\Microsoft Games\Age of Empires II`.

    !!! note "Non provato dai CD"
        Noi siamo partiti da una cartella già installata e aggiornata. L'installazione dai CD originali
        dovrebbe funzionare nello stesso modo, ma non l'abbiamo provata: se lo fai, raccontaci com'è andata.

### Installare UserPatch e cnc-ddraw

1. Estrai UserPatch nella cartella principale del gioco.
2. In Lutris, tasto destro sul gioco, **Esegui EXE all'interno del prefisso Wine** e scegli
   `SetupAoC.exe`. Premi **Install** e lascia le opzioni proposte.
3. Dallo zip di cnc-ddraw copia `ddraw.dll` e `ddraw.ini` nella cartella `age2_x1` del gioco.

### Configurare Lutris

Tasto destro sul gioco, **Configura**:

1. **Opzioni Gioco**:
    - **Eseguibile**: `age2_x1/age2_x1.exe` nella cartella del gioco.
    - **Argomenti**: `NOWND`.
    - **Cartella di lavoro**: la cartella `age2_x1` del gioco.
2. **Opzioni runner**:
    - **Versione Wine**: **GE-Proton (Latest)**.
    - In **Sovrascrivi DLL** aggiungi `ddraw` con valore `n,b`. Così Wine usa il `ddraw.dll` di
      cnc-ddraw invece del suo.
3. **Opzioni di sistema**, sezione Gamescope:
    - **Attiva Gamescope**.
    - **Risoluzione di Output** e **Risoluzione del Gioco**: quella del tuo schermo, per esempio
      `1920x1080`.
    - **Modalità in Finestra**: **Schermo intero** (di solito è già così).
4. Premi **Salva**.

### Impostare la risoluzione del gioco

Su Linux l'elenco delle risoluzioni nelle opzioni del gioco resta vuoto, quindi la risoluzione si scrive
nel registro di Windows del prefisso, **a gioco chiuso** (quando si chiude, il gioco la riscrive).

1. Tasto destro sul gioco, **Registro di Wine**. Se non lo vedi, è anche nel menu del pulsante con il
   bicchiere di vino, in basso.
2. Vai alla chiave
   `HKEY_CURRENT_USER\Software\Microsoft\Microsoft Games\Age of Empires II: The Conquerors Expansion\1.0`.
3. Imposta `Screen Width` e `Screen Height` (valori DWORD, in decimale) alla risoluzione scelta per
   gamescope, per esempio `1920` e `1080`.

## Verifica che funzioni

Avvia il gioco e inizia una partita: deve occupare tutto lo schermo, con il pannello in basso disegnato.
Il menu resta sempre a 800x600 al centro dello schermo, ed è normale.

## Se qualcosa va storto

### Schermo nero in partita, lampeggi neri

Gamescope non è attivo: controlla **Configura → Opzioni di sistema → Attiva Gamescope** e che il comando
`gamescope` esista:

```
which gamescope
```

Strade che abbiamo provato e che **non** risolvono: cambiare `renderer=` in `ddraw.ini`, usare dgVoodoo2,
attivare il driver Wayland di Wine (`PROTON_ENABLE_WAYLAND=1`). Quest'ultimo anzi impedisce l'avvio, con
l'errore «Impossibile inizializzare il sistema di gestione della grafica».

### Il gioco si chiude subito all'avvio

UserPatch installa una modalità finestra (`age2_x1/wndmode.dll`) che sotto Wine fa chiudere il gioco.
Controlla che negli **Argomenti** ci sia `NOWND`.

### Pannello in basso senza grafica, unità o edifici invisibili

Un file della grafica è rovinato. Reinstalla il gioco, o rimetti i file `.drs` della cartella `Data`
presi da una copia integra.

### Voglio togliere UserPatch

Avvia di nuovo `SetupAoC.exe` e premi **Uninstall**: torna l'eseguibile 1.0c.

## Per approfondire

- [UserPatch](https://userpatch.aiscripters.net/)
- [cnc-ddraw](https://github.com/FunkyFr3sh/cnc-ddraw)
- [gamescope](https://github.com/ValveSoftware/gamescope)
