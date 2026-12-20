---
title: Call of Duty 4 su Linux
description: Call of Duty 4 - Modern Warfare, campagna e multiplayer, su Linux con Lutris
autori: [Piero-93]
difficolta: intermedio
tempo: 30 minuti
ultima_verifica: 2026-12
---

## Cosa otterrai

Call of Duty 4 - Modern Warfare (2007) in Lutris, con la campagna e il multiplayer avviabili dallo stesso
gioco. Su un portatile con grafica Intel integrata (i5-10310U) gira a 1920x1080 con tutto al massimo
tranne l'antialiasing, a 48–55 FPS.

!!! tip "Hai il gioco su Steam?"
    Allora non ti serve questa guida: si avvia da Steam con Proton. Come va, lo racconta chi l'ha provato
    su [ProtonDB](https://www.protondb.com/).

## Cosa ti serve

- Aver fatto la guida [Giochi per Windows su Linux con Lutris](../giochi-windows-su-linux/index.md).
- La tua copia del gioco (DVD o installer), con l'ultima patch ufficiale.

## I passi

### Installare il gioco

1. Installa il gioco con Lutris come spiega la [guida di base](../giochi-windows-su-linux/index.md), poi
   la patch.
2. In **Configura → Opzioni Gioco → Eseguibile** scegli `iw3sp.exe` nella cartella del gioco: è la
   campagna.
3. In **Configura → Opzioni di sistema → Variabili d'ambiente** aggiungi
   `MESA_SHADER_CACHE_MAX_SIZE` con valore `4G`. Le schede video AMD e Intel tengono da parte gli
   effetti grafici già preparati, e con più spazio il gioco scatta meno nelle partite successive. Con una
   scheda NVIDIA non serve.

### Aggiungere il multiplayer

Il multiplayer è un altro eseguibile, `iw3mp.exe`. Lutris può avviarlo dallo stesso gioco, ma questa
opzione non ha una schermata: va scritta nel file di configurazione del gioco.

1. Chiudi Lutris.
2. Apri la cartella dei giochi di Lutris:
    - Lutris installato con il gestore pacchetti: `~/.local/share/lutris/games/`
    - Lutris da Flathub: `~/.var/app/net.lutris.Lutris/data/lutris/games/`
3. Apri con un editor di testo il file che comincia con `call-of-duty-4` (il nome dipende da come hai
   chiamato il gioco).
4. Sotto la sezione `game:`, dopo la riga `working_dir:`, aggiungi queste righe, mettendo al posto di
   `CARTELLA` lo stesso percorso che c'è in `working_dir:`. Gli spazi a inizio riga contano:

    ```yaml
      launch_configs:
      - name: Multiplayer
        exe: CARTELLA/iw3mp.exe
        working_dir: CARTELLA
    ```

5. Salva e riapri Lutris. Ora, quando premi **Gioca**, Lutris chiede se avviare il gioco normale o il
   multiplayer.

!!! note "Scorciatoia su Steam"
    Quando crei la scorciatoia su Steam, Lutris chiede quale delle due avviare: se le vuoi entrambe, creane
    due.

### Le impostazioni grafiche

Imposta la grafica dal menu **Opzioni** del gioco. Su una grafica integrata Intel, tutto al massimo con
l'antialiasing spento è un buon punto di partenza.

## Verifica che funzioni

Avvia la campagna e gioca la prima missione: deve essere fluida dopo il primo minuto, quando il gioco ha
finito di preparare gli effetti grafici.

## Se qualcosa va storto

### La grafica torna da sola a impostazioni basse

Il gioco ricalcola la grafica «consigliata» se non riconosce l'hardware. Se modifichi a mano il file di
configurazione (`players/profiles/<nome>/config.cfg`), non toccare le righe che cominciano con `sys_`:
devono restare quelle scritte dal gioco su questo PC.

### Le modifiche al file di configurazione spariscono

Il gioco riscrive la configurazione quando si chiude: modificala solo a gioco chiuso.

### Il multiplayer online

Noi abbiamo verificato solo che il multiplayer si avvia. Per giocare online molti usano server e client
della comunità: se ne provi uno, raccontaci com'è andata.
