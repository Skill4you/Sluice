# Sluice

**Converti immagini, testi e documenti in locale / Local image, text and document conversion**

Versione / Release **1.0.0** · macOS Apple Silicon (ARM64) · Windows x64 · Italiano / English

> **Stato del repository / Repository status — Distribuzione binaria / Binary distribution**
>
> **IT:** Questo repository ospita documentazione e pacchetti compilati nelle [Releases](../../releases). I link automatici di GitHub «Source code (zip)» e «Source code (tar.gz)» sono snapshot dei file del repository, **non** gli archivi dei sorgenti dell'applicazione. I sorgenti originali non sono pubblicati qui; di conseguenza, non è possibile verificare o riprodurre la compilazione a partire da questo repository. La licenza MIT dichiarata nel manifest e nel file `LICENSE` riguarda il software dell'autore; non implica la disponibilità dei sorgenti in questo repository né concessioni sui componenti di terzi. Gli hash SHA-256 consentono di confrontare i pacchetti con i valori pubblicati; non attestano sicurezza, firma o riproducibilità.
>
> **EN:** This repository hosts documentation and compiled packages in [Releases](../../releases). GitHub's automatic “Source code (zip)” and “Source code (tar.gz)” links are repository snapshots, **not** application source archives. Original source code is not published here; therefore builds cannot be audited or reproduced from this repository. The MIT license declared in the manifest and `LICENSE` applies to the author's software; it does not imply source availability in this repository or grant rights to third-party components. SHA-256 hashes enable users to compare packages against the published values; they do not establish security, signing or reproducibility.

## Italiano

Un'utilità desktop per trasformare immagini, testo e documenti DOCX mediante trascinamento, senza inviarli a un servizio di conversione remoto. Mostra anteprime e permette di salvare il risultato.

### Funzionalità

- Immagini: ridimensionamento, compressione, rimozione EXIF, esportazione AVIF, WebP, JPEG, PNG, SVG e PDF.
- Testo: pulizia, HTML/Markdown in testo semplice, formattazione e minificazione JSON, JSON in Markdown e TXT in PDF.
- DOCX: esportazione PDF e Markdown. Il formato legacy .doc non è supportato.
- Anteprima, salvataggio con nomi non sovrascritti e cronologia locale delle ultime 25 operazioni.

### Download e installazione

Apri la sezione **[Releases](../../releases)** e scegli il pacchetto della versione desiderata.

| Sistema | Pacchetto |
| --- | --- |
| macOS — Apple Silicon (M1 o successivo) | `Sluice-mac-arm64-ac65991.zip` |
| Windows — 64 bit (x64) | `Sluice-win32-x64-ac65991.zip` |

**macOS:** scarica lo ZIP, estrailo, sposta `Sluice.app` in Applicazioni e aprilo. Se macOS mostra un avviso di sicurezza, verifica la provenienza e la firma prima di procedere; non disabilitare le protezioni di sistema. La build ARM64 non è una build nativa per Mac Intel.

**Windows:** scarica lo ZIP ed estrai tutto in una cartella a tua scelta. Apri `Sluice.exe` dalla cartella estratta. Mantieni i file e le DLL insieme: non eseguire il singolo EXE dall'archivio. Se SmartScreen segnala il file, verifica provenienza e firma prima di procedere. Non è previsto un installer separato.

Per verificare l'integrità dei download confronta SHA-256 con [SHA256SUMS.txt](SHA256SUMS.txt). Su Windows: `Get-FileHash -Algorithm SHA256 <file.zip>`. Su macOS: `shasum -a 256 <file.zip>`.

### Come si usa

Trascina un file supportato, scegli una delle operazioni proposte, confronta l'anteprima e salva l'output. I risultati vengono salvati localmente; la cartella di default prevista dal codice è Download.

### Note importanti

Sluice non è un editor PDF né un convertitore universale. Non offre la conversione PDF→Word o OCR; l'output DOCX→PDF/Markdown può differire dall'impaginazione di Word. L'esportazione SVG non garantisce vettorializzazione. La cronologia JSON locale conserva informazioni sulle conversioni: cancellala dall'app se necessario.

I pacchetti sono build Electron autonome. Le versioni minime dei sistemi operativi e la firma/notarizzazione non sono state validate in un test di installazione indipendente. Per aggiornare, chiudi l'app, scarica il pacchetto della nuova release ed estrailo in una nuova cartella; su Mac sostituisci l'app solo dopo aver verificato il nuovo pacchetto.

### Licenza e attribuzioni

Il manifest dichiara MIT per il software dell'autore; le librerie incluse (tra cui Electron, React, sharp, pdf-lib, mammoth e turndown) mantengono le loro licenze. I sorgenti originali non sono presenti in questa distribuzione.

## English

A desktop utility for drag-and-drop conversion of images, text and DOCX documents, without sending files to a remote conversion service. Preview your work and save the result.

### Features

- Images: resize, compress, strip EXIF, export AVIF, WebP, JPEG, PNG, SVG and PDF.
- Text: cleanup, HTML/Markdown to plain text, pretty-print/minify JSON, JSON to Markdown and TXT to PDF.
- DOCX: export to PDF and Markdown. Legacy .doc is not supported.
- Preview, non-overwriting output names, and a local history of the last 25 operations.

### Download and installation

Open **[Releases](../../releases)** and choose the matching ZIP for your operating system.

| Platform | Package |
| --- | --- |
| macOS — Apple Silicon (M1 or later) | `Sluice-mac-arm64-ac65991.zip` |
| Windows — x64 | `Sluice-win32-x64-ac65991.zip` |

**macOS:** download and extract the ZIP, move `Sluice.app` into Applications, then launch it. If macOS displays a security warning, verify the origin and signature first; do not disable system protections. This ARM64 build is not a native Intel Mac build.

**Windows:** extract the full ZIP into a folder, then launch `Sluice.exe` from the extracted location. Keep all accompanying files together. Do not launch the EXE directly inside the ZIP. Investigate any SmartScreen warning and verify provenance and signature before continuing. No separate installer is supplied.

Verify the download using [SHA256SUMS.txt](SHA256SUMS.txt): `Get-FileHash -Algorithm SHA256 <file.zip>` (PowerShell) or `shasum -a 256 <file.zip>` (macOS).

### Quick start

Drop a supported file, choose an available operation, inspect the preview, and save the output. Results are saved locally; the default output folder in the code is Downloads.

### Important notes

Sluice is not a PDF editor or universal converter. It does not offer PDF-to-Word or OCR; DOCX-to-PDF/Markdown output may differ from Word layout. SVG export does not guarantee vector tracing. Local JSON history stores conversion information; clear it within the app when needed.

These are standalone Electron packages. Minimum OS versions and code signing/notarization have not been independently installation-tested. To update, quit the application, download the new release and extract it to a new folder; on macOS, replace the app only after verifying the new package.

### License and credits

The manifest declares MIT for the author's software; bundled libraries (including Electron, React, sharp, pdf-lib, mammoth and turndown) retain their licenses. Original source code is not included in this distribution.

## Release integrity / Integrità dei rilasci

**IT:** Verifica tutti i pacchetti scaricati con Python 3 (senza dipendenze esterne): `python tools/verify_release.py --directory PERCORSO_DOWNLOAD`. Il controllo automatico in Actions confronta esclusivamente i digest SHA-256 dichiarati dall'API GitHub con il manifest; i test associati verificano il verificatore, non l'applicazione. Non sostituisce test di installazione, firma o revisione dei sorgenti.

**EN:** Verify all downloaded release packages using Python 3 (no third-party dependencies): `python tools/verify_release.py --directory DOWNLOAD_PATH`. The Actions check compares GitHub-reported SHA-256 digests with the manifest; accompanying tests cover the verifier, not the application. This does not replace installation testing, signing or source review.

---

Un progetto di / A project by **Francesco Pollasto**.
