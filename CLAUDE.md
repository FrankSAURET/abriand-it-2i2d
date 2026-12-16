# ABriand IT-2I2D — consignes du projet

Pack d'extensions `electropol-fr.abriand-it-2i2d`, publié sur le Visual Studio Marketplace et sur Open VSX (depuis 2026.12.0). Contraintes locales complémentaires : [.github/copilot-instructions.md](.github/copilot-instructions.md).

## Publication — Trusted Publishing, AUCUN PAT (depuis le 02/12/2026)
Le PAT Marketplace est **supprimé** : plus de publication depuis le poste. La seule voie : une étiquette `v<version>` déclenche [publier.yml](.github/workflows/publier.yml) (GitHub Actions, OIDC), qui publie sur le Marketplace PUIS sur Open VSX (ajouté le 16/12/2026).
1. « On prépare la publication » : version calver du jour dans package.json et le lock, CHANGELOG daté, todo, `npm run compile`, enregistrement + envoi sur `main`.
2. « Publie » : `npm run publier` (vérifie CHANGELOG, enregistrement envoyé, étiquette libre, puis pose et envoie `v<version>`). `npm run publier -- --dry-run` construit le `.vsix` sans rien poser.
3. Frank approuve : Actions → le travail → **Review deployments** → `marketplace`. Je surveille (`gh run watch <id>`), puis vérifie en ligne : `npx @vscode/vsce show electropol-fr.abriand-it-2i2d` et `curl https://open-vsx.org/api/electropol-fr/abriand-it-2i2d/<version>` (200). Compter ~12 min entre « Published » et l'affichage.
4. Échec avant publication → corriger, retirer l'étiquette (`git push origin :v<version>` + `git tag -d`) et la reposer. Relance sans risque : « Re-run jobs » (`--skip-duplicate`). Open VSX seul en échec → vérifier d'abord avec `curl` si la version est en ligne, sinon « Re-run jobs ».
- **Open VSX, première version** : le Trusted Publishing y est refusé tant que l'extension n'existe pas. Frank dépose le `.vsix` (artefact du travail GitHub) sur open-vsx.org, puis déclare la politique (`FrankSAURET/abriand-it-2i2d`, `publier.yml`, `marketplace`).
- **`@vscode/vsce` ≥ 4.1.1** obligatoire : la 4.0.0 envoie l'échange OIDC sans `api-version` (400 de la Marketplace). Version figée exacte dans package.json, comme `ovsx` (1.3.0, gère `--trusted-publishing`).
