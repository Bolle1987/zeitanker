# Security

[Deutsche Version ↓](#sicherheit)

To report a security issue privately, open the **Security** tab of this repository and choose **Report a vulnerability**. Do not use public issues for security problems.

Only the latest release receives fixes.

## Verifying releases

You need GnuPG to verify the OpenPGP signature. Use "Download raw file" on the [key page](signing-key.asc). Save the APK, its `.sig` file and `signing-key.asc` in the same folder. Run the commands in that folder. Replace `VERSION` with the version number in the APK file name.

Check the OpenPGP key before you import it. The expected fingerprint is `32FF C32C 8C06 FD08 4DF2  79EE 5298 917E FAF8 3A05`.

```
gpg --show-keys --fingerprint signing-key.asc
```

Compare the full fingerprint with the one above and the one on the [signature page](https://boll.digital/signatures/). If all three match, import the key and verify the APK signature. Otherwise, stop.

```
gpg --import signing-key.asc
gpg --verify zeitanker-VERSION.apk.sig zeitanker-VERSION.apk
```

Install the APK only if GnuPG confirms a valid signature from this key. GnuPG may still warn that the key owner's identity is unverified.

Android also checks the signing certificates when updating an app. To compare the certificate fingerprints, use `apksigner` from the Android SDK Build Tools 37 or later.

```
apksigner verify --print-certs zeitanker-VERSION.apk
```

The certificates are issued to `CN=digital.boll.zeitanker`.

| Certificate | SHA-256 |
| --- | --- |
| RSA | `372d66b3e1f0a0c2c7df86200de4f0f54ab856083094cda8de65bdfb7ce08809` |
| ECDSA P-521 | `d29eef7ad346ca237906becdd3acc2ce5ce8d633915b1bc5a5beba6214f6fd4b` |
| ML-DSA-87 | `a332c93d228e0777e891d39327edd96daec404257d7ed0ebff47149632d213af` |

<table><tr></tr><tr><td width="10000"></td></tr></table>

# Sicherheit

Bitte melden Sie Sicherheitslücken vertraulich über **Security** → **Report a vulnerability**. Verwenden Sie dafür keine öffentlichen Issues. Nur die aktuelle Version erhält Korrekturen.

Für die Prüfung der OpenPGP-Signatur benötigen Sie GnuPG. Laden Sie den [Schlüssel](signing-key.asc) über "Download raw file" herunter. Speichern Sie die APK, die zugehörige `.sig`-Datei und `signing-key.asc` im selben Ordner. Führen Sie dort die [oben aufgeführten Befehle](#verifying-releases) aus. Ersetzen Sie `VERSION` durch die Versionsnummer aus dem Dateinamen.

Vergleichen Sie den vollständigen Fingerabdruck vor dem Import mit der Angabe oben und der [Signaturseite](https://boll.digital/signatures/). Importieren Sie den Schlüssel nur, wenn alle drei Werte übereinstimmen.

Installieren Sie die APK nur, wenn `gpg` eine gültige Signatur dieses Schlüssels bestätigt. Auch bei gültiger Signatur kann GnuPG melden, dass die Identität des Schlüsselinhabers unbestätigt ist. Brechen Sie bei fehlgeschlagener Signaturprüfung ab.

Mit `apksigner` aus den Android SDK Build Tools ab Version 37 können Sie die SHA-256-Werte der Signaturzertifikate mit der Tabelle oben vergleichen.
