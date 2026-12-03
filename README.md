# CTF Write-ups

Ce dépôt est une collection de comptes rendus (_write-ups_) pour des challenges Capture The Flag (CTF). Il sert de portfolio personnel, de support d'apprentissage et de référence pour revoir les concepts de cybersécurité abordés pendant les exercices.

Les solutions sont principalement publiées en français, avec une traduction anglaise lorsque celle-ci est disponible dans chaque document.

## Objectif

- Documenter les méthodes utilisées pour résoudre des challenges CTF.
- Conserver les commandes, outils, raisonnements et notions clés rencontrés.
- Mettre en pratique les domaines de la cybersécurité dans un cadre autorisé.
- Servir de base à la révision et au partage de connaissances.

> Les techniques décrites dans ce dépôt doivent être utilisées uniquement dans des environnements auxquels vous avez droit d'accéder, comme les plateformes CTF, des laboratoires personnels ou des systèmes explicitement autorisés.

## Contenu

Le dépôt contient **92 write-ups**, organisés en sept catégories sous `CyLab/`.

| Catégorie                                                 | Description                                                               | Nombre de write-ups |
| --------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------: |
| [Artificial Intelligence](CyLab/Artificial_Intelligence/) | Perceptrons, réseaux de neurones, entraînement et vérification de modèles |                  15 |
| [Binary Exploitation](CyLab/Binary_Exploitation/)         | Exploitation mémoire, chaînes de format, heap et PIE                      |                   8 |
| [Cryptography](CyLab/Cryptography/)                       | Hachage, chiffrement et techniques cryptographiques                       |                   2 |
| [Forensic](CyLab/Forensic/)                               | Analyse de fichiers, git, réseau, Wi-Fi, images et artefacts              |                  20 |
| [General Skills](CyLab/General_Skills/)                   | Ligne de commande, SSH, encodages, Git et notions générales               |                  20 |
| [Reverse Engineering](CyLab/Reverse_Engineering/)         | Analyse de binaires, assembleur et transformation de données              |                   7 |
| [Web Exploitation](CyLab/Web_Exploitation/)               | Vulnérabilités web, injections, sessions et téléchargement de fichiers    |                  20 |

## Structure du dépôt

```text
CTF-Writeups/
├── README.md
└── CyLab/
    ├── Artificial_Intelligence/
    ├── Binary_Exploitation/
    ├── Cryptography/
    ├── Forensic/
    ├── General_Skills/
    ├── Reverse_Engineering/
    └── Web_Exploitation/
```

Chaque dossier représente une catégorie de challenges. Les noms des fichiers correspondent généralement au nom du challenge, avec l'extension Markdown `.md`.

## Structure d'un write-up

Les documents suivent principalement cette organisation :

1. **Titre du challenge**
2. **Informations** : plateforme, auteur, catégorie et difficulté
3. **Description** : contexte fourni par le challenge
4. **Méthode** : étapes de résolution et résultats obtenus
5. **Flag** : valeur finale du challenge
6. **Notions retenues** : vulnérabilités, concepts et bonnes pratiques

Certains fichiers proposent une version française puis une version anglaise.

## Exploitation du dépôt

### Lire les write-ups en local

Clonez le dépôt puis ouvrez-le dans VS Code ou dans n'importe quel éditeur Markdown :

```bash
git clone https://github.com/ayadi-yassine/CTF-Writeups.git
cd CTF-Writeups
```

### Naviguer depuis GitHub

Vous pouvez parcourir les catégories directement depuis les dossiers `CyLab/`, puis sélectionner le fichier Markdown du challenge recherché.

### Rechercher une technique ou un mot-clé

Depuis un terminal Git, vous pouvez rechercher du contenu dans tous les write-ups :

```bash
git grep -i "format string"
git grep -i "hashcat"
git grep -i "privilege escalation"
```

Dans VS Code, utilisez `Ctrl+Shift+F` pour effectuer une recherche sur l'ensemble du dépôt.

## Exemples de sujets abordés

- Identification de formats de hachage et attaque par dictionnaire avec Hashcat
- Vulnérabilités de chaînes de format et exploitation de binaires
- Analyse de systèmes de fichiers, archives et artefacts forensiques
- Recherches dans l'historique Git
- Téléversement de fichiers non sécurisé et élévation de privilèges
- Encodages, assembleur, programmation mémoire et chiffrement

## Ajouter un nouveau write-up

Pour contribuer ou ajouter une nouvelle solution :

1. Créez le fichier dans la catégorie appropriée.
2. Utilisez un nom court correspondant au nom du challenge.
3. Décrivez les étapes logiques de résolution, pas seulement les commandes finales.
4. Ajoutez les fichiers, résultats ou indications utiles lorsqu'ils sont nécessaires à la compréhension.
5. Évitez d'inclure des secrets, clés privées ou données personnelles.

Un nouveau document Markdown peut suivre ce modèle :

```markdown
# Write-Up : NOM_DU_CHALLENGE

## Informations du Challenge

- Plateforme / Événement :
- Auteur :
- Catégorie :
- Difficulté :

## Description

Contexte du challenge.

## Étapes de résolution

Expliquez les observations, hypothèses, commandes et résultats.

## Flag

`votre_flag`

## Notions retenues

Résumez les techniques et les bonnes pratiques mises en évidence.
```

## Licence et usage responsable

Ce dépôt est fourni à des fins éducatives. Les informations peuvent varier selon les plateformes ou les modifications apportées aux challenges.

Ne testez pas les techniques présentées sur des systèmes tiers sans autorisation explicite. Les exercices, payloads et commandes sont destinés à l'apprentissage défensif et au travail en CTF.
