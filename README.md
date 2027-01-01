# EpiGuard — Android releases / Rilasci Android

**Giulia Casaldi — GJ917 Research Lab**

EpiGuard è un diario personale gratuito e uno strumento di supporto quotidiano. EpiGuard is a free personal diary and daily support tool.

## Ricerca scientifica / Scientific research

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25756245.svg)](https://doi.org/10.5281/zenodo.25756245)

**From Cybersecurity Anomaly Detection to Privacy-Preserving Physiological Signal Research: EpiGuard–NeuroFusion** — Giulia Casaldi, version 0.1 (2026), Zenodo. [Read the preprint / Leggi il preprint](https://doi.org/10.5281/zenodo.25756245).

Protocollo di ricerca non sottoposto a peer review; non dimostra efficacia clinica. / Research protocol, not peer reviewed; it does not establish clinical efficacy.

La licenza CC BY 4.0 si applica al preprint, non al software proprietario. / The CC BY 4.0 license applies to the preprint, not the proprietary software.

## Disclaimer medico / Medical disclaimer

Non è un dispositivo medico certificato, non diagnostica né prevede crisi epilettiche e non sostituisce cure, pareri medici o servizi di emergenza. Non utilizzarlo per decisioni terapeutiche o come unico sistema di allarme.

It is not a certified medical device, does not diagnose or predict seizures, and does not replace medical advice, treatment or emergency services. Do not rely on it for treatment decisions or as your sole alert system.

## Installazione e aggiornamenti / Installation and updates

1. Apri / Open [GitHub Releases](https://github.com/gcasaldi/epiguard-releases/releases). Scarica / Download the signed APK and matching .sha256 file.
2. Verifica / Verify the APK checksum using `sha256sum -c EpiGuard-v1.3.3-beta-release.apk.sha256` or Windows PowerShell `Get-FileHash EpiGuard-v1.3.3-beta-release.apk -Algorithm SHA256` and compare with the checksum file.
3. Installa / Install [Obtainium](https://github.com/ImranR98/Obtainium/releases) and add `https://github.com/gcasaldi/epiguard-releases` as the app source. Enable prereleases for beta updates. Obtainium checks for updates automatically; Android may require installation confirmation.
4. Mantieni un backup / Keep a backup. Never uninstall to bypass a signature mismatch.

## Certificato di firma / Signing certificate

Expected SHA-256 certificate fingerprint (provided by the developer):

`B4ACBCC801602146AEF6E4F1B6592FD62B5E01AF1975C9DE4F1C50D136C9AE2F`

This is the certificate fingerprint, not the APK file checksum. Verify with Android SDK `apksigner verify --print-certs`.

## Distribuzione / Distribution

Gratuito per uso personale. Il codice sorgente rimane proprietario e privato. Nessuna licenza open-source è concessa. Tutti i diritti riservati.

Free for personal use. Source code remains proprietary and private. No open-source license is granted. All rights reserved.

Beta software: bugs and limitations are possible. Only verified signed APKs and matching checksums are intended for distribution here.


## Proprietary license / Licenza proprietaria

Copyright © 2026-2027 Giulia Casaldi — GJ917 Research Lab — All Rights Reserved / Tutti i diritti riservati. Official EpiGuard distributions are free for personal non-commercial use only. No unauthorized copying, modification, decompilation, redistribution or commercial use, subject to mandatory law and third-party licenses. See [LICENSE](LICENSE).
