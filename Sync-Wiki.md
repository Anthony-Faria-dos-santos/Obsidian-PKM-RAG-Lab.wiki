# Sync wiki

Le wiki GitHub est un dépôt Git séparé du dépôt principal. Pour garder le wiki versionné en même temps que le code, on stocke la source dans `docs/wiki/` et on synchronise vers le wiki GitHub à la demande.

## Pourquoi cette gymnastique

Le wiki GitHub est sympa à consulter, mais son dépôt n'apparaît pas dans le repo principal. En gardant les sources dans `docs/wiki/`, on a :

- Versionnement unique avec le reste du dépôt.
- Revue par PR possible avant publication.
- Possibilité de régénérer le wiki entier en cas de perte.

## Première publication

Le wiki GitHub doit être initialisé une fois manuellement. Aller sur :

```
https://github.com/Anthony-Faria-dos-santos/Obsidian-PKM-RAG-Lab/wiki
```

Cliquer sur "Create the first page", écrire deux lignes, sauvegarder. Le dépôt wiki existe désormais.

## Cloner le dépôt wiki

```bash
git clone https://github.com/Anthony-Faria-dos-santos/Obsidian-PKM-RAG-Lab.wiki.git Obsidian-PKM-RAG-Lab.wiki
```

Le `.wiki.git` à la fin n'est pas une faute de frappe. C'est l'URL réelle du dépôt wiki. Le clone est généralement placé à côté du repo principal :

```
AI_Workshop/
├── obsidian-Brain/                  Repo principal
└── Obsidian-PKM-RAG-Lab.wiki/       Clone du wiki
```

## Synchroniser depuis `docs/wiki/`

Méthode simple, à la main, depuis la racine du dépôt principal :

```bash
# Copier les pages
cp docs/wiki/*.md ../Obsidian-PKM-RAG-Lab.wiki/

# Pousser
cd ../Obsidian-PKM-RAG-Lab.wiki
git add .
git commit -m "wiki: sync from docs/wiki/ at $(date +%Y-%m-%d)"
git push
```

Variante PowerShell :

```powershell
Copy-Item docs\wiki\*.md ..\Obsidian-PKM-RAG-Lab.wiki\ -Force
cd ..\Obsidian-PKM-RAG-Lab.wiki
git add .
git commit -m "wiki: sync from docs/wiki/ at $(Get-Date -Format yyyy-MM-dd)"
git push
```

## Convention de nommage et liens internes

Le wiki GitHub mappe les noms de fichiers sur les URLs des pages. Quelques règles :

- `Home.md` correspond à la page d'accueil.
- Les espaces dans le titre sont remplacés par des tirets dans l'URL.
- Pas d'accents dans les noms de fichiers, GitHub ne les gère pas toujours bien dans les URLs. On utilise `Regles-Redaction.md`, pas `Règles-Rédaction.md`.

**Liens internes : sans extension `.md`.** GitHub Wiki interprète `[Texte](Page.md)` comme un lien vers le fichier brut (raw view), pas vers la page rendue. La syntaxe correcte est `[Texte](Page)` :

```markdown
Voir [Installation](Installation) pour le setup.
```

Cette règle s'applique aussi dans `docs/wiki/`. Sur GitHub, le rendu Markdown des pages dans `docs/wiki/` traite les liens sans extension comme des liens relatifs, ce qui les casse côté repo principal, mais c'est un compromis assumé : la source de vérité est le wiki, pas la prévisualisation dans `docs/wiki/`. Pour naviguer la doc en local, ouvrir directement les fichiers du clone wiki.

## Script de sync, à venir

Ouvert dans la roadmap : un script PowerShell `scripts/sync-wiki.ps1` qui :

1. Vérifie que le dépôt wiki existe localement à `..\Obsidian-PKM-RAG-Lab.wiki\`.
2. Copie les fichiers `docs/wiki/*.md` vers le clone.
3. Commit et push automatique avec un message daté.
4. Affiche le diff avant push, pour relecture humaine.

Tant que ce script n'existe pas, on fait le sync à la main avec les commandes ci-dessus.
