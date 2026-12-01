# SCRIMINS : LA DERNIÈRE VISITE — version Windows

<img src="build/icon.png" width="128" alt="Icône de SCRIMINS">

Démo jouable du jeu d'horreur 3D à la première personne **SCRIMINS : LA DERNIÈRE VISITE**, empaquetée en application Windows autonome à partir du jeu HTML d'origine.

**Version actuelle : 2.0.0 « L'USINE »**

> Explorez l'ancien complexe MondoMôme, échappez aux Scrimins et résolvez l'enquête.

## Téléchargement

L'exécutable se trouve dans les [releases](../../releases/latest) du dépôt :

**`SCRIMINS-La-Derniere-Visite.exe`** (~130 Mo)

- Windows 10 / 11, 64 bits.
- Aucune installation : double-cliquez sur le fichier `.exe`.
- Le jeu fonctionne entièrement hors ligne.
- L'exécutable n'est pas signé numériquement. Au premier lancement, Windows SmartScreen peut afficher un avertissement : cliquez sur **Informations complémentaires**, puis **Exécuter quand même**. Certains antivirus peuvent également signaler un faux positif sur les exécutables Electron non signés.
- Le premier lancement peut prendre quelques secondes : l'application se décompresse dans le dossier temporaire avant de s'ouvrir.

## Commandes

| Action | Touche |
| --- | --- |
| Se déplacer | ZQSD / WASD ou flèches |
| Regarder | Souris (cliquer sur l'écran pour capturer la souris) |
| Courir | Maj |
| S'accroupir | Ctrl |
| Interagir | E |
| Lampe torche | F |
| Photo / flash | Clic gauche |
| Viser | Clic droit maintenu |
| Carnet d'enquête | J |
| Pause | Échap |
| Plein écran | F11 ou Alt+Entrée |

## Contenu du dépôt

```
.
├── main.js        # Fenêtre Electron (plein écran, raccourcis, sécurité)
├── index.html     # Jeu HTML d'origine, repris tel quel
├── build/         # Icône de l'application
├── package.json   # Configuration Electron + electron-builder
└── README.md
```

## Lancer depuis les sources

```bash
npm install
npm start
```

## Construire l'exécutable

```bash
npm install
npm run dist
```

Le fichier `dist/SCRIMINS-La-Derniere-Visite.exe` est généré.

## Notes

- L'application utilise Electron (moteur Chromium) : rendu WebGL, audio et sauvegarde locale fonctionnent comme dans un navigateur.
- La progression et les réglages sont enregistrés dans `%APPDATA%\scrimins-la-derniere-visite`.
- Le jeu et son contenu restent la propriété de leur auteur original. Ce dépôt ne fait que fournir un empaquetage Windows.
