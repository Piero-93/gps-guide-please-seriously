---
title: Giochi per Windows su Linux con Lutris
description: Installare un gioco per Windows su Linux con Lutris e GE-Proton, e averlo anche in Steam
autori: [Piero-93]
difficolta: principiante
tempo: 20 minuti
ultima_verifica: 2026-12
---

## Cosa otterrai

Un gioco per Windows che si avvia su Linux con un clic, dal menu delle applicazioni o da Steam. Ogni gioco
ha il suo prefisso Wine, cioè il suo piccolo «Windows finto»: se un gioco si rompe, gli altri non se ne
accorgono.

Le guide di [Age of Empires II](../age-of-empires-ii-su-linux/index.md),
[Call of Duty 4](../call-of-duty-4-su-linux/index.md) e [Battlefield 2](../battlefield-2-su-linux/index.md)
partono da qui.

## Cosa ti serve

- Un PC con Linux e i driver della scheda video aggiornati.
- Il gioco: il programma di installazione (dal DVD o scaricato dal negozio dove l'hai comprato).
- Una connessione a Internet: al primo avvio si scaricano circa 600 MB.

!!! tip "Se il gioco è su Steam"
    Se il gioco ce l'hai su Steam, non ti serve questa guida: in Steam, tasto destro sul gioco,
    **Proprietà → Compatibilità**, attiva **Forza l'uso di uno specifico strumento di compatibilità** e
    scegli Proton.

## I passi

### Installare Lutris

=== "Arch, CachyOS"

    ```
    sudo pacman -S lutris
    ```

=== "Fedora"

    ```
    sudo dnf install lutris
    ```

=== "Debian, Ubuntu, Mint"

    La versione nei repository è spesso vecchia: meglio quella di Flathub.

    ```
    flatpak install flathub net.lutris.Lutris
    ```

1. Apri Lutris una prima volta e aspetta che finisca di scaricare i suoi componenti (c'è una barra in basso).

### Installare il gioco

1. In Lutris premi **+** in alto a sinistra e scegli **Installa un gioco Windows da un eseguibile**.
2. Scrivi il **Nome gioco**. Lascia **Windows 10 64-bit (Predefinito)** e premi **Installa**.
3. Lutris propone la cartella d'installazione, per esempio `~/Games/nome-del-gioco`: lasciala. Quella
   cartella diventa il prefisso Wine del gioco.
4. Quando chiede il file d'installazione, scegli il programma di installazione del gioco (di solito
   `setup.exe`).
5. Segui l'installazione come faresti su Windows, lasciando la cartella proposta dal gioco.
6. Alla fine Lutris cerca da solo l'eseguibile del gioco. Se poi il gioco non parte, o parte il programma
   di installazione, sistemalo a mano: tasto destro sul gioco, **Configura → Opzioni Gioco → Eseguibile**.

### Scegliere la versione di Wine

1. Tasto destro sul gioco, **Configura**.
2. Scheda **Opzioni runner**: in **Versione Wine** scegli **GE-Proton (Latest)**.
3. Premi **Salva**.

**GE-Proton (Latest)** vuol dire «sempre l'ultima GE-Proton»: quando ne esce una nuova, Lutris la scarica
da solo al primo avvio del gioco.

### Aggiungere il gioco a Steam e al menu

1. Chiudi Steam.
2. In Lutris, tasto destro sul gioco, **Crea una scorciatoia su steam**.
3. Se vuoi, sempre con il tasto destro, **Crea scorciatoia nel menu delle applicazioni**.
4. Riapri Steam: il gioco è nella libreria e si avvia anche dalla modalità Big Picture.

## Verifica che funzioni

Premi **Gioca** in Lutris. Il primo avvio può durare qualche minuto, poi deve comparire il menu del gioco.

## Se qualcosa va storto

### Al primo avvio non succede niente per minuti

Lutris sta scaricando GE-Proton (circa 600 MB). Aspetta. Se il download si interrompe, ricomincia da capo
al lancio successivo. Per evitarlo, in **Configura → Opzioni runner → Versione Wine** scegli una versione
fissa già scaricata invece di **GE-Proton (Latest)**.

### Il gioco non parte e non si capisce perché

Tasto destro sul gioco, **Mostra log**: gli errori sono lì. Copia le ultime righe in una issue o
chiedi a un amico.

### Voglio ricominciare da capo

Rimuovi il gioco da Lutris (tasto destro, **Rimuovi**) e cancella la cartella del suo prefisso Wine in
`~/Games`.

## Per approfondire

- [Lutris](https://lutris.net/)
- [GE-Proton](https://github.com/GloriousEggroll/proton-ge-custom)
- [ProtonDB](https://www.protondb.com/): come va un gioco con Proton, secondo chi l'ha provato
