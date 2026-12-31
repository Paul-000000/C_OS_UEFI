# OS UEFI

Un petit système d'exploitation 64 bits (x86_64) écrit en **C** et en **assembleur**, sans aucune bibliothèque externe. Il démarre directement en **UEFI**, dans QEMU ou sur un vrai PC, et lance un interpréteur de commandes.

C'est un projet d'apprentissage : le but est de comprendre ce qui se passe entre l'allumage de la machine et l'exécution d'un programme.

![Capture d'écran de l'OS dans QEMU](docs/capture.png)

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Démarrage rapide](#démarrage-rapide)
- [Commandes du shell](#commandes-du-shell)
- [Lancer sur un vrai PC](#lancer-sur-un-vrai-pc)
- [Comment ça marche](#comment-ça-marche)
- [Structure du projet](#structure-du-projet)
- [Limites connues](#limites-connues)
- [Feuille de route](#feuille-de-route)

## Fonctionnalités

- **Chargeur UEFI** : lit `kernel.bin`, récupère l'écran et la carte mémoire, puis quitte les services UEFI.
- **Mémoire physique** : allocation de pages de 4 Ko avec un bitmap.
- **Mémoire virtuelle** : pagination à 4 niveaux et une table de pages par processus.
- **Tas** : `malloc` et `free`, avec découpage et fusion des blocs, et agrandissement automatique.
- **Multitâche préemptif** : changement de processus à chaque tick du timer (60 Hz), et mise en sommeil.
- **Protection des piles** : page de garde et détection des débordements. Un processus fautif est arrêté sans bloquer le reste du système.
- **Interruptions** : GDT, TSS, IDT, PIC, timer PIT et clavier PS/2 (AZERTY).
- **Affichage** : console en couleur avec défilement, double tampon et bandeau d'état en direct (temps, processus, clavier, mémoire).

## Démarrage rapide

### 1. Installer les outils

Sur Ubuntu ou Debian :

```bash
sudo apt install clang lld nasm binutils make qemu-system-x86 qemu-system-gui ovmf
```

### 2. Récupérer le projet

```bash
git clone https://gitlab.com/c1540808/os-uefi.git
cd os-uefi
```

### 3. Compiler et lancer

```bash
make rung
```

QEMU s'ouvre et le shell apparaît après quelques secondes. Cette commande utilise KVM : ton utilisateur doit avoir accès à `/dev/kvm`.

| Commande | Effet |
|---|---|
| `make` | Compile le chargeur et le noyau dans `sortie/` |
| `make rung` | Compile et lance QEMU avec une fenêtre graphique |
| `make run` | Lance QEMU dans le terminal, sans fenêtre : utile pour les messages du firmware, mais l'écran de l'OS n'y est pas visible |
| `make cle` | Copie la dernière version compilée sur la clé USB |
| `make clean` | Supprime les fichiers générés |
| `make reset` | Nettoie, recompile et lance QEMU |

## Commandes du shell

| Commande | Effet |
|---|---|
| `help` | Affiche la liste des commandes |
| `ps` | Liste les processus, leur état et la taille de leur pile |
| `kill` | Arrête tous les processus et relance le shell |
| `time` | Affiche le temps écoulé depuis le démarrage |
| `proc` | Lance un processus de test qui se réveille toutes les 5 secondes |
| `info` | Affiche les informations sur l'écran et le noyau |
| `clear` | Efface la console |
| `tas` | Affiche les blocs du tas |
| `map` | Affiche la carte mémoire fournie par l'UEFI |
| `err_div_0` | Provoque une division par zéro |
| `err_mem` | Provoque un débordement de tampon |
| `err_rec` | Provoque une récursion infinie |

Les flèches haut et bas font défiler la console.

## Lancer sur un vrai PC

Il faut une clé USB formatée en **FAT32** et un PC x86_64 qui démarre en UEFI.

1. Compile le projet avec `make`.
2. Copie le dossier `sortie/EFI` à la racine de la clé, pour obtenir :

   ```text
   EFI/BOOT/BOOTX64.EFI
   EFI/BOOT/kernel.bin
   ```

3. Désactive **Secure Boot** dans les réglages du PC : le chargeur n'est pas signé.
4. Redémarre et choisis la clé dans le menu de démarrage.

`make cle` fait la copie automatiquement. Adapte d'abord `USB_PATH` dans `EFI_cle.sh` au chemin de ta clé.

> **Attention :** ce script supprime le dossier `EFI` déjà présent sur la clé.

## Comment ça marche

```text
Firmware UEFI
   │  lance EFI/BOOT/BOOTX64.EFI
   ▼
Chargeur (src/uefi/uefi.c)
   │  charge kernel.bin à l'adresse 0x100000
   │  récupère l'écran et la carte mémoire
   │  quitte les services UEFI
   ▼
Noyau (src/kernel.c)
   │  affichage → mémoire → consoles → interruptions → processus
   ▼
Shell (src/commandes.c)
```

Chaque commande du shell s'exécute dans son propre processus. Tout le code tourne en mode noyau (ring 0).

| Zone | Adresse virtuelle |
|---|---|
| Noyau | à partir de `0x100000` |
| Tas | à partir de `0x10000000000` |
| Pile de chaque processus | juste en dessous de `0x100000000000` |

## Structure du projet

```text
os-uefi/
├── Makefile
├── linker.ld             # Organisation du noyau en mémoire
├── EFI_cle.sh            # Copie de l'OS sur une clé USB
├── docs/                 # Images du readme
└── src/
    ├── uefi/             # Chargeur et définitions UEFI
    ├── kernel.c          # Point d'entrée du noyau
    ├── memoire/          # Pages physiques, pagination, tas et piles
    ├── interruptions/    # GDT, TSS, IDT, PIC et gestion des erreurs
    ├── processus/        # Ordonnanceur et changement de contexte
    ├── io/               # Écran, clavier et texte formaté
    ├── console.c         # Consoles et défilement
    ├── commandes.c       # Shell et commandes
    ├── timer.c           # Timer et horloge
    ├── string.c          # Chaînes de caractères
    ├── vecteur.h         # Tableau dynamique générique (macro)
    ├── font.c            # Police 8×16
    └── types.h           # Types de base (u8, u64, bool...)
```

La compilation crée aussi `obj/`, `sortie/` et `sortie_qemu/`.

## Limites connues

- Clavier PS/2 uniquement : un clavier USB ne marche que si le firmware l'émule en PS/2.
- Shift et Verr. Maj ne sont pas encore pris en compte.
- Pas de système de fichiers ni de programmes externes.
- Un seul cœur du processeur est utilisé.
- Sans KVM, l'émulation est trop lente : le shell peut ne pas démarrer.
- Avec `-O2`, le compilateur neutralise `err_mem` et `err_rec`, qui ne provoquent plus d'erreur.

## Feuille de route

- [ ] Pilote USB
- [ ] Clavier et souris USB
- [ ] Trackpad
- [ ] Système de fichiers FAT32
- [ ] Fenêtres
- [ ] Tas plus rapide (liste doublement chaînée)
- [ ] Nombres aléatoires
