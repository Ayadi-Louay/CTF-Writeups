# Write-Up : Forensics Git 0

---

## 🇫🇷 Version Française

### 📋 Informations du Challenge

- **Nom du challenge :** Forensics Git 0
- **Plateforme / Événement :** picoCTF 2026
- **Auteur :** LT 'syreal' Jones
- **Catégorie :** Forensics
- **Difficulté :** Medium[cite: 12]

---

### 📝 Description

> _"Can you find the flag in this disk image? Download the disk image here."_[cite: 12]

Ce challenge d'analyse forensique combine l'inspection d'une image disque (`disk.img`), l'extraction d'une partition Linux (`ext4`) et l'exploration de l'historique d'un dépôt **Git** caché dans le système de fichiers.

---

### 🔍 Étape 1 : Inspection de la table des partitions de `disk.img`

Un premier filtrage rapide avec `strings disk.img | grep academy` révèle un indice sur le format du drapeau (`The CyLab Academy flag format is 'academy{}' where there is some leetspeak phrase in between the curly braces`), mais pas directement le flag.

On inspecte alors la structure des partitions de l'image disque de 1 Gio à l'aide de `fdisk -lu` :

```bash
$ fdisk -lu disk.img
Disk disk.img: 1 GiB, 1073741824 bytes, 2097152 sectors
Units: sectors of 1 * 512 = 512 bytes
...
Device     Boot   Start     End Sectors  Size Id Type
disk.img1  *       2048  616447  614400  300M 83 Linux
disk.img2        616448 1140735  524288  256M 82 Linux swap / Solaris
disk.img3       1140736 2097151  956416  467M 83 Linux
```

On identifie trois partitions :
- `disk.img1` : partition Linux de 300 Mio (`/boot`).
- `disk.img2` : partition d'échange Linux swap de 256 Mio.
- **`disk.img3` :** partition principale Linux de 467 Mio débutant au secteur **`1140736`** et comptant **`956416`** secteurs (de 512 octets chacun).

---

### 🛠️ Étape 2 : Extraction de la partition `ext4` avec `dd` et `binwalk`

On découpe la troisième partition (`disk.img3`) à l'aide de `dd`, puis on extrait l'intégralité de son système de fichiers `ext4` avec `binwalk -e` :

```bash
$ dd if=disk.img of=disk.dd1 skip=1140736 count=956416
956416+0 records in
956416+0 records out
489684992 bytes (490 MB, 467 MiB) copied, 2.4027 s, 204 MB/s

$ binwalk -e disk.dd1
```

L'extraction génère le répertoire `_disk.dd1.extracted/ext-root/` contenant l'arborescence complète du système Linux (`bin`, `etc`, `home`, `lib`, `root`, `sbin`, `usr`, `var`).

---

### 🚩 Étape 3 : Exploration du dépôt Git et récupération du Flag

En parcourant le répertoire personnel de l'utilisateur `ctf-player`, on découvre un dossier `Code/secrets/` contenant le fichier `note.txt` (renfermant l'indice déjà observé avec `strings`) ainsi qu'un dépôt Git :

```bash
$ cd _disk.dd1.extracted/ext-root/home/ctf-player/Code/secrets
$ ls
note.txt

$ cat note.txt
The CyLab Academy flag format is 'academy{}' where there is some leetspeak phrase in between the curly braces
```

En consultant l'historique des commits avec `git log`, le message du commit révèle la chaîne à encapsuler dans le format `academy{...}` :

```bash
$ git log
commit 3ced9d485766883f3e3d3526f43418b7e6468e1a (HEAD -> master)
Author: ctf-player <ctf-player@example.com>
Date:   Wed Nov 19 08:49:27 2025 +0000

    Wrap this phrase in the flag format: g17_1n_7h3_d15k_041217d8
```

**Flag :** `academy{g17_1n_7h3_d15k_041217d8}`

---

### 💡 Key Takeaways / Notions retenues

- **Découpage et montage de partitions disque :** L'association de `fdisk -lu` (pour relever le secteur de départ et le nombre de secteurs) et de `dd` permet d'isoler proprement une partition spécifique (`disk.img3`) avant de l'extraire avec `binwalk -e` ou de la monter en boucle (`mount -o loop`).
- **Artéfacts Git en forensique :** Les métadonnées d'un dépôt Git (`.git/logs`, messages de commits dans `git log`, anciens commits ou branches) conservent souvent des informations sensibles ou des indices introuvables dans les fichiers visibles du répertoire de travail.

---

---

## 🇬🇧 English Version

### 📋 Challenge Info

- **Challenge Name:** Forensics Git 0
- **Platform / Event:** picoCTF 2026
- **Author:** LT 'syreal' Jones
- **Category:** Forensics
- **Difficulty:** Medium[cite: 12]

---

### 📝 Description

> _"Can you find the flag in this disk image? Download the disk image here."_[cite: 12]

This digital forensics challenge combines disk partition analysis (`disk.img`), `ext4` filesystem extraction, and inspecting a **Git** repository's commit history hidden inside the user's home directory.

---

### 🔍 Step 1: Inspecting the Partition Table of `disk.img`

Running `strings disk.img | grep academy` yields a hint about the flag format (`The CyLab Academy flag format is 'academy{}' where there is some leetspeak phrase in between the curly braces`), but not the flag itself.

Next, we inspect the partition layout of the 1 GiB disk image using `fdisk -lu`:

```bash
$ fdisk -lu disk.img
Disk disk.img: 1 GiB, 1073741824 bytes, 2097152 sectors
Units: sectors of 1 * 512 = 512 bytes
...
Device     Boot   Start     End Sectors  Size Id Type
disk.img1  *       2048  616447  614400  300M 83 Linux
disk.img2        616448 1140735  524288  256M 82 Linux swap / Solaris
disk.img3       1140736 2097151  956416  467M 83 Linux
```

Three partitions are present:
- `disk.img1`: 300 MiB Linux partition (`/boot`).
- `disk.img2`: 256 MiB Linux swap partition.
- **`disk.img3`:** 467 MiB main Linux root partition starting at sector **`1140736`** with a length of **`956416`** sectors (512 bytes each).

---

### 🛠️ Step 2: Carving & Extracting the `ext4` Partition with `dd` and `binwalk`

We carve out the third partition (`disk.img3`) using `dd` and extract its `ext4` filesystem with `binwalk -e`:

```bash
$ dd if=disk.img of=disk.dd1 skip=1140736 count=956416
956416+0 records in
956416+0 records out
489684992 bytes (490 MB, 467 MiB) copied, 2.4027 s, 204 MB/s

$ binwalk -e disk.dd1
```

This extracts the full Linux root directory structure into `_disk.dd1.extracted/ext-root/` (`bin`, `etc`, `home`, `lib`, `root`, `sbin`, `usr`, `var`).

---

### 🚩 Step 3: Inspecting the Git Repository & Retrieving the Flag

Navigating into `ctf-player`'s home directory reveals `Code/secrets/`, containing `note.txt` (the flag-format hint seen earlier) alongside a Git repository:

```bash
$ cd _disk.dd1.extracted/ext-root/home/ctf-player/Code/secrets
$ ls
note.txt

$ cat note.txt
The CyLab Academy flag format is 'academy{}' where there is some leetspeak phrase in between the curly braces
```

Checking the commit history via `git log` reveals the commit message containing the leetspeak flag body:

```bash
$ git log
commit 3ced9d485766883f3e3d3526f43418b7e6468e1a (HEAD -> master)
Author: ctf-player <ctf-player@example.com>
Date:   Wed Nov 19 08:49:27 2025 +0000

    Wrap this phrase in the flag format: g17_1n_7h3_d15k_041217d8
```

**Flag:** `academy{g17_1n_7h3_d15k_041217d8}`

---

### 💡 Key Takeaways

- **Partition Carving & Filesystem Extraction:** Combining `fdisk -lu` (to find the exact starting sector and sector count) with `dd` isolates target partitions cleanly so they can be unpacked with `binwalk -e` or mounted via loop devices (`mount -o loop`).
- **Git Artifacts in Digital Forensics:** Even when working-tree files contain no secrets, `.git` repositories preserve commit messages (`git log`), file diffs, and historical revisions that frequently hold flags or sensitive credentials.