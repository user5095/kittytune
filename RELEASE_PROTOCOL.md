# Fine di ogni sessione di debug: pubblicare

Richiesta dell'utente (2026-12-08): alla fine di ogni sessione di debug in cui il codice è cambiato,
pubblicare da soli, senza chiedere: commit, merge delle novità dell'autore, push, release.

## Passi

1. **Test**: `./gradlew :app:testDebugUnitTest`. I 3 di `SimpMusicIntegrationTest` (rete) falliscono già.
2. **Commit** delle modifiche sul branch `custom`.
3. **Novità dell'autore** (`alan7383/kittytune`):
   ```sh
   TAG=$(gh api repos/alan7383/kittytune/releases/latest --jq .tag_name)
   git fetch upstream --no-tags
   git fetch upstream tag "$TAG" --no-tags
   git merge-base --is-ancestor "$TAG" HEAD || git merge --no-ff "$TAG"
   ```
   Si unisce l'ultima **release**, non `upstream/main`. `git fetch --tags` fallisce (storia riscritta).
4. **Conflitti**: tenere le funzioni del fork sulla struttura nuova dell'autore.
5. **Dopo il merge, controllare** (si perdono anche senza conflitto):
   - `data/network/GithubApi.kt`: i link release puntano a `user5095`, non ad `alan7383`
   - `ITALIAN("it")` in `AppLanguage`; chiavi del fork in tutte le lingue, senza doppioni
   - avanti/indietro registrano la cronologia (`addToHistory = true`)
   - libreria: playlist mostrate subito (cache `cached_online_library`)
   - radio automatica da YouTube Music; import YouTube Music; tema pixel; tasto Download nel player
   - `StreamResolver.raceInOrder` usa `providerRaceScope`, non `coroutineScope {}`
   - `skipToPreloaded`: "avanti" riusa il brano già preparato
   - `DjFlowController.onTrackChanged`: analisi del ritmo solo con DJ Flow o vibrazioni musicali
6. **Test di nuovo**, commit del merge, `git push origin custom`.
7. **Release**: `gh workflow run custom-release.yml -R user5095/kittytune --ref custom`,
   poi `gh run watch <id> -R user5095/kittytune --exit-status` e verificare con `gh release list`.
8. **Riferire** in poche righe: versione pubblicata, novità unite, cosa non è stato provato.

## Mai

- Push verso `upstream`, push di tag dell'autore, force push.
- Disinstallare l'app dal telefono, o installare una build locale sopra la release (manca la chiave: si perdono i dati).
- Pubblicare se non compila o se falliscono test diversi dai 3 noti: dirlo all'utente.
