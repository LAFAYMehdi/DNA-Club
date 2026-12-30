<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/logo-horizontal-fr-dark.png"><img src="images/logo-horizontal-fr.png" alt="MehdiModsFM" width="360"></picture></p>

<p align="center"><a href="README.md">English</a> · <b>Français</b></p>

# DNA Club : vos règles de club, vos carrières

Jouez selon vos propres règles de club : créez des filtres de recherche `.fmf` natifs et configurez des restrictions territoriales ou salariales en local sous Windows, sans aucune collecte de données. Pour Football Manager 27.

**[Télécharger DNA Club v1.1.0](https://github.com/MehdiModsFM/DNA-Club/releases/latest)** (Windows 10 / 11, 64 bits) · [Site officiel](https://mehdimodsfm.com/dna-club-fr) · Testé avec FM27 27.2.1 (Steam et Xbox Game Pass ; support Epic Games ajouté)

![Interface de DNA Club](images/outil-interface-fr.webp)

## Modules inclus

**Créateur de filtres joueurs** — produit des fichiers `.fmf` prêts à charger dans votre dossier Documents, sans autre logiciel.
- Postes, rôles, tranches d'âge, pied préféré
- Fin de contrat, valeur maximale et plafond de salaire hebdomadaire
- Défis régionaux (formation ou ville de naissance) et import de modèles

**Règles sur mesure et préréglages** — restrictions de transfert, plafonds salariaux, limites d'âge ou contrôle du onze, en mémoire vive uniquement.
- Territoire, nation unique, multi-nations (autoriser ou exclure), zéro transfert
- Option **Libérer les joueurs non éligibles du club** (équipe A + jeunes) avec aperçu et confirmation une fois la partie chargée
- 36 préréglages de défis (30 prêts, 6 partiels : chaque carte indique ce qui reste manuel), en français ou en anglais
- Fermer le jeu rétablit son fonctionnement normal

<p align="center"><img src="images/outil-regles-fr.webp" alt="Ajout d’une règle" width="640"></p>

## Installation

1. Téléchargez `DNA-Club-v1.1.0-win64.zip` depuis les [Releases](https://github.com/MehdiModsFM/DNA-Club/releases/latest).
2. Clic droit sur le zip, *Extraire tout*. Gardez tout le dossier `DNA-Club` ensemble.
3. Lancez `DNA-Club.exe`. Rien d'autre à installer.
4. Si Windows affiche « Windows a protégé votre ordinateur », vérifiez l'empreinte SHA-256 ci-dessous, puis cliquez sur *Informations complémentaires* et *Exécuter quand même*.
5. Choisissez un préréglage (ou un club et une règle), puis *Appliquer et lancer FM27*.
6. Créez ou chargez votre partie **après** l'application de la règle.

## Vérifier le téléchargement

L'application n'est pas signée numériquement : SmartScreen ou l'antivirus peut afficher une alerte. Dans PowerShell :

```powershell
certutil -hashfile DNA-Club-v1.1.0-win64.zip SHA256
```

```text
5de11ff145050a15917399f42d56d951b653ba3587a3792c831a9380ba087823  DNA-Club-v1.1.0-win64.zip
be2c6d43455080587fec83fdf887f9d5e2b2491d10c4d4c7d2427d42a478df8e  DNA-Club/DNA-Club.exe
```

## Bon à savoir

- FM27 retient l'éligibilité d'un joueur dès que sa fiche a été ouverte : appliquez la règle avant de charger la partie.
- Les recruteurs et le staff peuvent encore proposer des joueurs hors règle.
- Pour inclure les clubs formateurs dans un filtre de recherche, chargez d'abord votre partie dans FM27 (leurs numéros dépendent des championnats chargés). Les villes de naissance fonctionnent même jeu fermé.
- Sur une version du jeu que l'outil ne reconnaît pas, il refuse d'appliquer la règle sans rien modifier.
- Usage solo et hors ligne, à vos risques. Gardez une copie de vos sauvegardes.

## Aide

- [Signaler un bug](https://github.com/MehdiModsFM/DNA-Club/issues/new?labels=bug)
- [Proposer une amélioration](https://github.com/MehdiModsFM/DNA-Club/issues/new?labels=enhancement)
- [Demander un préréglage](https://github.com/MehdiModsFM/DNA-Club/issues/new?labels=preset)

## Conditions

Gratuit pour un usage personnel, hors ligne et en solo. Toute redistribution, mise en miroir, revente ou réutilisation commerciale sans accord écrit est interdite. Fourni « en l'état », sans garantie. Voir [LICENSE](LICENSE).

MehdiModsFM est un projet indépendant et non commercial, sans lien avec Sports Interactive ni SEGA. Football Manager et FM27 sont des marques de leurs propriétaires. Les illustrations sont sans visage et décoratives ; toute personne concernée peut en demander le retrait par un ticket.
