# StriveOut v1.1.0 — Your outdoor Edge

## Risoluzione errore "No jobs were run" su GitHub Actions
L'errore `.github/workflows/build-apk.yml: No jobs were run` si verifica quando GitHub Actions non riesce a validare il file YAML o i runner non vengono avviati correttamente (ad esempio per sintassi `branches: ["**"]` o riferimenti ad action esterne non risolte).
In `StriveOut-android-github-v12.zip` il file `.github/workflows/build-apk.yml` usa sintassi YAML standard verificata e genera l'artifact **`StriveOut-v1.1.0-signed.apk`**.
