# Ludex

Une bibliothèque de jeux locale pour Windows, conçue comme un mode canapé personnel.

## Premier démarrage

```powershell
npm.cmd install
npm.cmd run dev
```

Au démarrage, l’application analyse Steam, Epic, les jeux reconnus par Windows et les raccourcis de jeux du Bureau. Pour Steam, seules les entrées officiellement classées comme jeux sont importées : les logiciels, outils, benchmarks, redistribuables et serveurs dédiés sont automatiquement retirés.

Les installations locales peuvent être importées en choisissant un dossier de jeux complet ou directement un fichier `.exe`, `.bat` ou `.cmd`. L’analyse de dossier ignore les désinstalleurs, installateurs, outils de support et redistribuables, puis sélectionne l’exécutable principal de chaque jeu.

Les jaquettes Steam sont téléchargées puis mises en cache localement. Pour les autres jeux, Ludex utilise l’icône Windows de l’exécutable ou du raccourci. Une image `.jpg`, `.png` ou `.webp` personnalisée peut également être choisie depuis chaque carte.

## Commandes

- `npm.cmd run dev` : développement avec rechargement automatique
- `npm.cmd test` : tests des détecteurs
- `npm.cmd run build` : compilation de l’interface
- `npm.cmd run dist` : création de l’installeur Windows

Les données de la bibliothèque sont enregistrées dans le dossier utilisateur d’Electron, jamais dans le cloud.
