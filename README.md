<div align="center">

<img src="assets/logo.png" width="160" alt="IGLOO">

# IGLOO

![Versione](https://img.shields.io/badge/versione-1.4.1-c0392b) ![Sistemi](https://img.shields.io/badge/Linux_·_Windows-0078d4) ![Licenza](https://img.shields.io/badge/Licenza-MIT-blue)

[![Scarica il .deb](https://img.shields.io/badge/⬇_Scarica-rp--igloo__1.4.1__all.deb-c0392b?style=for-the-badge&logo=debian&logoColor=white)](https://github.com/Redpenguin67/IGLOO/releases/download/v1.4.1/rp-igloo_1.4.1_all.deb)

</div>

---

## 🎯 A cosa serve

Le chiavi API di tutti i programmi Red-Penguin, inserite una volta sola: IGLOO le custodisce in un unico archivio locale, le verifica con il servizio e le rende disponibili a FALCO, LINCE, VARCO, ARIANNA e GRIFONE, che le leggono anche con IGLOO chiuso.

## ✨ Che cosa fa

- 📋 **Elenco già pronto:** al primo avvio l'archivio nasce con tutti i servizi che i programmi conoscono (Gemini, Groq, DeepSeek, OpenRouter, HIBP, EmailRep, URLhaus, Shodan, VirusTotal, GitHub, ArcGIS); un servizio nuovo si aggiunge modificando `catalogo.json`
- 🚪 **Primo avvio guidato:** Gemini e Groq sono obbligatorie; IGLOO le chiede e le prova prima di salvarle, oppure le riprende da un file di salvataggio
- ✔️ **Prova della chiave:** ogni chiave si verifica con il suo servizio (per le AI anche quanti modelli sono disponibili); «Prova tutte» le controlla in un colpo e distingue una chiave sbagliata da una rete bloccata (VPN)
- 💾 **Esporta e Importa:** tutte le chiavi in un file di salvataggio, per ripristinarle o portarle su un altro PC; all'importazione scegli voce per voce quali sostituire
- 🔑 **Chiavi personalizzate:** un servizio non in elenco si aggiunge con un nome a scelta, e i programmi lo leggono con lo stesso nome
- 🔒 **Sicurezza:** archivio leggibile solo dal tuo utente; le chiavi non compaiono mai in log, report o messaggi d'errore; la rete si usa solo per la Prova
- 🐧 **Red Penguin OSINT Suite:** crea la categoria di menu della suite, custodisce il tema notte/giorno comune e propone di installare gli altri programmi

## Cosa serve

Debian 12 e derivate (LMDE, Ubuntu, Kali) con Python 3 e PyQt6, oppure Windows 10/11 con il setup. Le chiavi si ottengono dai siti dei servizi: Gemini e Groq sono gratuite.

## ⬇️ Scarica

Versione **1.4.1** · 🐧 Linux · 🪟 Windows (setup.exe)

| File | Che cos'è |
|---|---|
| [`rp-igloo_1.4.1_all.deb`](https://github.com/Redpenguin67/IGLOO/releases/download/v1.4.1/rp-igloo_1.4.1_all.deb) | 📦 Pacchetto per Linux |
| [`IGLOO-1.4.1-setup.exe`](https://github.com/Redpenguin67/IGLOO/releases/download/v1.4.1/IGLOO-1.4.1-setup.exe) | 🪟 Setup per Windows |
| [`IGLOO_v1.4.1_Scheda.pdf`](https://github.com/Redpenguin67/IGLOO/releases/download/v1.4.1/IGLOO_v1.4.1_Scheda.pdf) | 📄 Scheda |
| [`IGLOO_v1.4.1_Manuale_Operativo.pdf`](https://github.com/Redpenguin67/IGLOO/releases/download/v1.4.1/IGLOO_v1.4.1_Manuale_Operativo.pdf) | 📘 Manuale operativo |
| [`IGLOO_Credits.pdf`](https://github.com/Redpenguin67/IGLOO/releases/download/v1.4.1/IGLOO_Credits.pdf) | 🏷️ Credits |

Tutti i file sono anche nella [Release v1.4.1](https://github.com/Redpenguin67/IGLOO/releases/tag/v1.4.1); la versione precedente è fra le [Release](https://github.com/Redpenguin67/IGLOO/releases).

## 🚀 Installazione su Linux

Scarica i file nella stessa cartella, apri un terminale lì e installa:
```bash
sudo apt install ./rp-igloo_1.4.1_all.deb
```
Lo trovi nel menu principale, categoria **Red Penguin OSINT Suite**, o con il comando `rp-igloo`. Si installa sopra la versione precedente: i parametri restano. I documenti sono anche in `/usr/share/doc/rp-igloo/`.

Se la cartella è nella tua home, alla fine apt può scrivere «Lo scaricamento è eseguito come root, ma non in una sandbox…»: è solo un avviso, l'installazione è completa.

## 🪟 Windows

Scarica [`IGLOO-1.4.1-setup.exe`](https://github.com/Redpenguin67/IGLOO/releases/download/v1.4.1/IGLOO-1.4.1-setup.exe) e avvialo: installa il programma con il suo menu Start; si disinstalla dal Pannello di controllo. Provato su Windows 11.

> [!IMPORTANT]
> **Avviso dell'antivirus.** Alcuni motori antivirus possono segnalare il `setup.exe` o il programma installato
> come sospetti. Sono **falsi positivi**: una reazione frequente ai programmi Python trasformati in eseguibile e
> **non firmati digitalmente**. Confronta l'impronta SHA-256 qui sotto e guarda il referto pubblico di VirusTotal.

| File | SHA-256 | VirusTotal |
|---|---|---|
| `IGLOO-1.4.1-setup.exe` | `d7d35ec59e56332490fd1046119c25e68215dbfc766570234416d4e72692d782` | [Referto](https://www.virustotal.com/gui/file/d7d35ec59e56332490fd1046119c25e68215dbfc766570234416d4e72692d782) |

- **PowerShell:** `Get-FileHash .\IGLOO-1.4.1-setup.exe -Algorithm SHA256`
- Al primo avvio Windows può mostrare *«Windows ha protetto il PC»* (SmartScreen) perché il file non è firmato: verificata l'impronta, scegli **Ulteriori informazioni → Esegui comunque**.

## 🔎 Impronte SHA-256

```
c8b0c1c5f3e2d47461982211cd22fac02847b9001bc87484065f67becb266f3f  rp-igloo_1.4.1_all.deb
d7d35ec59e56332490fd1046119c25e68215dbfc766570234416d4e72692d782  IGLOO-1.4.1-setup.exe
```
Su Linux: `sha256sum <nome del file>`. Ogni nuova versione ha impronte diverse: confronta sempre con questa pagina.

## ⚖️ Uso lecito

> [!WARNING]
> Usa questo programma solo su sistemi, reti e dati di cui sei responsabile o per cui hai un'autorizzazione scritta. L'autore declina ogni responsabilità per un uso non corretto o illegale del software.

---

<div align="center">

⬅️ **[Torna a Red Penguin OSINT Suite](https://redpenguin67.github.io/suite.html)**

<sub>Powered by Red-Penguin 🐧 · licenza MIT · <a href="mailto:IamRedPenguin@proton.me">IamRedPenguin@proton.me</a></sub>

</div>
