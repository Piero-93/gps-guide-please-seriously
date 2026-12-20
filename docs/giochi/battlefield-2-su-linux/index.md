---
title: Battlefield 2 su Linux
description: Battlefield 2 e Special Forces su Linux con Lutris, a 1080p
autori: [Piero-93]
difficolta: intermedio
tempo: 45 minuti
ultima_verifica: 2026-12
---

## Cosa otterrai

Battlefield 2 (2005) e l'espansione Special Forces in Lutris, avviabili dallo stesso gioco. Su un portatile
con grafica Intel integrata (i5-10310U) gira a 1920x1080 con tutto su Alto e l'antialiasing spento, a 80–90
FPS.

## Cosa ti serve

- Aver fatto la guida [Giochi per Windows su Linux con Lutris](../giochi-windows-su-linux/index.md).
- La tua copia di Battlefield 2 e, se vuoi, di Special Forces, con l'ultima patch ufficiale (1.5).

## I passi

### Installare il gioco

1. Installa il gioco con Lutris come spiega la [guida di base](../giochi-windows-su-linux/index.md), poi
   Special Forces e la patch.
2. In **Configura → Opzioni Gioco**:
    - **Eseguibile**: `BF2.exe` nella cartella del gioco.
    - **Argomenti**: `+menu 1 +fullscreen 1`.
3. In **Configura → Opzioni di sistema → Variabili d'ambiente** aggiungi
   `MESA_SHADER_CACHE_MAX_SIZE` con valore `4G`. Le schede video AMD e Intel tengono da parte gli
   effetti grafici già preparati, e con più spazio il gioco scatta meno nelle partite successive. Con una
   scheda NVIDIA non serve.

### Aggiungere Special Forces

Special Forces si avvia con lo stesso `BF2.exe` e argomenti diversi. Lutris può avviarlo dallo stesso
gioco, ma questa opzione non ha una schermata: va scritta nel file di configurazione del gioco.

1. Chiudi Lutris.
2. Apri la cartella dei giochi di Lutris:
    - Lutris installato con il gestore pacchetti: `~/.local/share/lutris/games/`
    - Lutris da Flathub: `~/.var/app/net.lutris.Lutris/data/lutris/games/`
3. Apri con un editor di testo il file che comincia con `battlefield-2`.
4. Sotto la sezione `game:`, dopo la riga `working_dir:`, aggiungi queste righe, mettendo al posto di
   `CARTELLA` lo stesso percorso che c'è in `working_dir:`. Gli spazi a inizio riga contano:

    ```yaml
      launch_configs:
      - name: Special Forces
        exe: CARTELLA/BF2.exe
        args: +menu 1 +fullscreen 1 +modPath mods/xpack +ignoreAsserts 1
        working_dir: CARTELLA
    ```

5. Salva e riapri Lutris. Ora, quando premi **Gioca**, Lutris chiede se avviare Battlefield 2 o Special
   Forces.

### Il profilo e la grafica

1. Avvia il gioco e crea un profilo dal menu.
2. Imposta la grafica da **Opzioni → Video**.

Le impostazioni video stanno anche in un file, `Video.con`, nella cartella del profilo dentro il prefisso
Wine: `drive_c/users/steamuser/Documents/Battlefield 2/Profiles/0001/`. Si può modificare a mano, a gioco
chiuso, per esempio per la risoluzione:

```
VideoSettings.setResolution 1920x1080@60Hz
```

## Verifica che funzioni

Avvia una partita in solitario su una mappa piccola: deve essere fluida dopo il primo minuto.

!!! tip "Vedere gli FPS"
    In **Configura → Opzioni di sistema → Variabili d'ambiente** aggiungi `DXVK_HUD` con valore `fps`:
    il numero di fotogrammi al secondo compare in alto a sinistra.

## Se qualcosa va storto

### Il profilo creato a mano non compare

Il gioco scarta i profili copiati o creati a mano. Fai creare il profilo al gioco, poi modifica i suoi file.

### Le modifiche a Video.con spariscono

Il gioco riscrive la configurazione quando si chiude: modificala solo a gioco chiuso.

### Il multiplayer online

I server ufficiali sono spenti da anni. La comunità usa [BF2Hub](https://www.bf2hub.com/), che noi non
abbiamo ancora provato: se lo fai, raccontaci com'è andata.
