# Kodimans Server Panel — APT-Repository

Signiertes APT-Repository für **Kodimans Server Panel** (Ubuntu 24.04, `amd64`).
Hier liegen ausschließlich die Pakete und der Repository-Index — kein Quellcode.

Ausgeliefert über GitHub Pages: <https://kodiman1402.github.io/kodimans-panel-apt>

## Installation

```bash
curl -fsSL https://kodiman1402.github.io/kodimans-panel-apt/kodimans-panel-archive.asc \
  | sudo tee /usr/share/keyrings/kodimans-panel-archive.asc >/dev/null
echo 'deb [signed-by=/usr/share/keyrings/kodimans-panel-archive.asc] https://kodiman1402.github.io/kodimans-panel-apt stable main' \
  | sudo tee /etc/apt/sources.list.d/kodimans-panel.list
sudo apt-get update && sudo apt-get install -y kodimans-panel
```

Kein `apt-key`, kein `[trusted=yes]`: der Schlüssel gilt über `signed-by=` nur für
dieses eine Repository.

## Signatur prüfen

```bash
curl -fsSL https://kodiman1402.github.io/kodimans-panel-apt/kodimans-panel-archive.asc \
  | gpg --show-keys --with-colons | awk -F: '/^fpr:/{print $10}'
# erwartet: 84E59B6FC4ABC13A66E6877638D2F1971AF657DF
```

Ein anderer Fingerprint heißt: nicht dieses Repository. Der Schlüssel ist
sign-only (ed25519), passphrasegeschützt und gültig bis 30.11.2029.

## Aufbau

```
dists/stable/InRelease                        clearsignter Index (apt bevorzugt ihn)
dists/stable/Release, Release.gpg             Klartext-Index + abgetrennte Signatur
dists/stable/main/binary-amd64/Packages(.gz)  Paketliste
pool/main/k/kodimans-panel/                   die .deb-Dateien
kodimans-panel-archive.asc                    öffentlicher Archivschlüssel
index.html                                    Startseite der Pages-Auslieferung
```

Alle Versionen bleiben im Pool. Rückschritt also mit
`sudo apt-get install kodimans-panel=<version>`; verfügbare Versionen zeigt
`apt-cache policy kodimans-panel`.

## Release-Stand

Der Branch `gh-pages` enthält je Veröffentlichung **einen** Commit ohne
Vorgeschichte (Force-Push), damit die Historie nicht um die ~27 MB pro Release
wächst. Prüfsummen und Versionshinweise stehen unter
<https://github.com/Kodiman1402/kodimans-panel-apt/releases>.
