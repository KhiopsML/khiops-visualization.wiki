- [Stéphane] pointer vers la bonne version du NPM de khiops-visualization
- [Stéphane] Vérifier les pbs de peer-dep, entre le package.json et le package.lock, si nécessaire supprimer le yarn.lock, package-lock.json, tt réinstaller et tester 
- [Stéphane] ```yarn setTag x.y.z``` pour tager et pusher
- [AUTO] A chaque tag commençant par v*, lancement de la CI avec publication de la release en DRAFT
- [Luc-Aurélien] dl de l’exe, signature et upload
- [Stéphane] modification du sha512 et supression du size dans latest.yml

`$hash = Get-FileHash -Algorithm SHA512 -Path .\khiops-covisualization-Setup-X.Y.Z.exe`

`$lowercaseHash = $hash.Hash.ToLower()`

`Write-Output $lowercaseHash`
- [Stéphane] création de la release note
- [Stéphane] publication en Beta ou Latest
- [Stéphane] Fermer la milestone github