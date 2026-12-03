# Write-Up : Forensics Git 1

---

## 🇫🇷 Version Française

### 📋 Informations du Challenge

- **Nom du challenge :** Forensics Git 1
- **Plateforme / Événement :** picoCTF 2026
- **Auteur :** LT 'syreal' Jones
- **Catégorie :** Forensics
- **Difficulté :** Medium[cite: 13]

---

### 📝 Description

> _"Can you find the flag in this disk image? Download the disk image here."_[cite: 13]

Dans la continuité de **Forensics Git 0**, ce challenge combine la décompression et l'extraction d'une partition Linux (`ext4`) depuis une image disque (`disk.img.gz`) avec la récupération d'un fichier supprimé dans l'historique d'un dépôt **Git**.

---

### 🔍 Étape 1 : Décompression et inspection de la table des partitions

On commence par décompresser l'archive `disk.img.gz`, puis on inspecte la géométrie des partitions de l'image disque à l'aide de `file` et `fdisk -lu` :

```bash
$ gzip -d disk.img.gz

$ fdisk -lu disk.img
Disk disk.img: 1 GiB, 1073741824 bytes, 2097152 sectors
Units: sectors of 1 * 512 = 512 bytes
...
Device     Boot   Start     End Sectors  Size Id Type
disk.img1  *       2048  616447  614400  300M 83 Linux
disk.img2        616448 1140735  524288  256M 82 Linux swap / Solaris
disk.img3       1140736 2097151  956416  467M 83 Linux
```

La troisième partition (`disk.img3`, système de fichiers Linux de 467 Mio) débute au secteur **`1140736`** et s'étend sur **`956416`** secteurs de 512 octets.

---

### 🛠️ Étape 2 : Extraction de la partition `ext4` avec `dd` et `binwalk`

On isole la partition `disk.img3` via `dd`, puis on extrait son système de fichiers `ext4` avec `binwalk -e` :

```bash
$ dd if=disk.img of=disk.img3 bs=512 skip=1140736 count=956416
956416+0 records in
956416+0 records out
489684992 bytes (490 MB, 467 MiB) copied, 2.24282 s, 218 MB/s

$ binwalk -e disk.img3
```

L'extraction crée le dossier `_disk.img3.extracted/ext-root/` contenant l'arborescence complète du système Linux (`bin`, `etc`, `home`, `lib`, `root`, `sbin`, `usr`, `var`).

---

### 🚩 Étape 3 : Exploration de l'historique Git et restauration de `flag.txt`

En naviguant jusqu'au répertoire `_disk.img3.extracted/ext-root/home/ctf-player/Code/secrets`, un simple `ls` semble indiquer un dossier vide, mais `ls -la` révèle la présence d'un répertoire caché **`.git`** :

```bash
$ cd _disk.img3.extracted/ext-root/home/ctf-player/Code/secrets
$ ls -la
total 12
drwxrwxr-x 3 kali kali 4096 Dec  3 21:56 .
drwxrwxr-x 3 kali kali 4096 Dec  3 21:56 ..
drwxrwxr-x 7 kali kali 4096 Dec  3 21:56 .git

$ git log
commit 852b30c418e4161544c86b92cb92a2f8915f61ef (HEAD -> master)
Author: ctf-player <ctf-player@example.com>
Date:   Wed Nov 19 09:20:05 2025 +0000

    Remove flag

commit 2a25cc47c382540ecf63a6e97216d7c211d58c0f
Author: ctf-player <ctf-player@example.com>
Date:   Wed Nov 19 09:20:05 2025 +0000

    Add flag
```

Le commit le plus récent (`852b30c...`) a supprimé le fichier contenant le flag, mais le commit précédent (`2a25cc4...`, _"Add flag"_) conserve intacte la version précédente. Il suffit de basculer sur ce commit avec `git checkout` pour restaurer `flag.txt` et lire son contenu :

```bash
$ git checkout 2a25cc47c382540ecf63a6e97216d7c211d58c0f
HEAD is now at 2a25cc4 Add flag

$ ls
flag.txt

$ cat flag.txt
academy{g17_r3m3mb3r5_d4ddf904}
```

**Flag :** `academy{g17_r3m3mb3r5_d4ddf904}`

---

### 💡 Key Takeaways / Notions retenues

- **Persistance de l'historique dans Git :** Supprimer un fichier et valider la suppression dans un commit (`Remove flag`) ne l'efface pas de l'historique du dépôt. Tous les objets précédents restent stockés dans `.git/objects/` et accessibles via `git log` et `git checkout <commit_hash>` (ou `git show <commit_hash>:flag.txt`).
- **Visibilité des fichiers cachés (`ls -la`) :** En analyse forensique, un répertoire apparemment vide peut dissimuler des dossiers cachés (commençant par `.`, comme `.git`) renfermant l'intégralité des preuves recherchées.

---

---

## 🇬🇧 English Version

### 📋 Challenge Info

- **Challenge Name:** Forensics Git 1
- **Platform / Event:** picoCTF 2026
- **Author:** LT 'syreal' Jones
- **Category:** Forensics
- **Difficulty:** Medium[cite: 13]

---

### 📝 Description

> _"Can you find the flag in this disk image? Download the disk image here."_[cite: 13]

Building on **Forensics Git 0**, this challenge combines decompressing and carving an `ext4` Linux partition from a disk image (`disk.img.gz`) with recovering a deleted file from a **Git** repository's commit history.

---

### 🔍 Step 1: Decompressing & Inspecting the Partition Table

First, we decompress `disk.img.gz` and inspect the partition layout of `disk.img` using `file` and `fdisk -lu`:

```bash
$ gzip -d disk.img.gz

$ fdisk -lu disk.img
Disk disk.img: 1 GiB, 1073741824 bytes, 2097152 sectors
Units: sectors of 1 * 512 = 512 bytes
...
Device     Boot   Start     End Sectors  Size Id Type
disk.img1  *       2048  616447  614400  300M 83 Linux
disk.img2        616448 1140735  524288  256M 82 Linux swap / Solaris
disk.img3       1140736 2097151  956416  467M 83 Linux
```

The third partition (`disk.img3`, a 467 MiB Linux partition) starts at sector **`1140736`** and spans **`956416`** 512-byte sectors.

---

### 🛠️ Step 2: Carving & Extracting the `ext4` Partition with `dd` and `binwalk`

We carve `disk.img3` using `dd` and unpack its `ext4` filesystem with `binwalk -e`:

```bash
$ dd if=disk.img of=disk.img3 bs=512 skip=1140736 count=956416
956416+0 records in
956416+0 records out
489684992 bytes (490 MB, 467 MiB) copied, 2.24282 s, 218 MB/s

$ binwalk -e disk.img3
```

This extracts the full Linux directory hierarchy into `_disk.img3.extracted/ext-root/` (`bin`, `etc`, `home`, `lib`, `root`, `sbin`, `usr`, `var`).

---

### 🚩 Step 3: Exploring Git History & Restoring `flag.txt`

Navigating to `_disk.img3.extracted/ext-root/home/ctf-player/Code/secrets`, a plain `ls` shows no visible files, but `ls -la` reveals a hidden **`.git`** directory:

```bash
$ cd _disk.img3.extracted/ext-root/home/ctf-player/Code/secrets
$ ls -la
total 12
drwxrwxr-x 3 kali kali 4096 Dec  3 21:56 .
drwxrwxr-x 3 kali kali 4096 Dec  3 21:56 ..
drwxrwxr-x 7 kali kali 4096 Dec  3 21:56 .git

$ git log
commit 852b30c418e4161544c86b92cb92a2f8915f61ef (HEAD -> master)
Author: ctf-player <ctf-player@example.com>
Date:   Wed Nov 19 09:20:05 2025 +0000

    Remove flag

commit 2a25cc47c382540ecf63a6e97216d7c211d58c0f
Author: ctf-player <ctf-player@example.com>
Date:   Wed Nov 19 09:20:05 2025 +0000

    Add flag
```

Although the latest commit (`852b30c...`) deleted the flag file, the earlier commit (`2a25cc4...`, _"Add flag"_) still preserves it. Checking out that commit restores `flag.txt` and reveals the flag:

```bash
$ git checkout 2a25cc47c382540ecf63a6e97216d7c211d58c0f
HEAD is now at 2a25cc4 Add flag

$ ls
flag.txt

$ cat flag.txt
academy{g17_r3m3mb3r5_d4ddf904}
```

**Flag:** `academy{g17_r3m3mb3r5_d4ddf904}`

---

### 💡 Key Takeaways

- **Git History Retention:** Deleting a file and committing its removal (`Remove flag`) does not purge it from repository history. Previous snapshots remain stored inside `.git/objects/` and can be recovered via `git log` and `git checkout <commit_hash>` (or `git show <commit_hash>:flag.txt`).
- **Always Check Hidden Entries (`ls -la`):** In forensic investigations, an apparently empty directory can hide dotfiles or directories (such as `.git`) containing the full revision history of deleted artifacts.