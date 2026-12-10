# 🦀 Chum Bucket — Opération Pâté de Crabe

> Plankton vous engage. Votre mission : infiltrer le nouveau serveur du Crabe Croustillant et voler la recette secrète du pâté de crabe.

CTF *insecure by design* conçu de A à Z : **6 étapes, 5 flags**, de la reconnaissance web jusqu'à l'élévation de privilèges.

---

## 🎯 Le scénario

Mr. Krabs a informatisé son restaurant pour gagner encore plus de pognon… en économisant sur la sécurité.
Dans la peau d'un cyber-mercenaire, vous partez du site web public et progressez de compte en compte jusqu'aux fichiers protégés de Mr. Krabs.

## 🗺️ Architecture

| Machine | Rôle |
|---|---|
| **Kali Linux** | Machine de l'attaquant |
| **Debian** — *Crabe Croustillant* | Serveur cible : HTTP + SSH, comptes `bob`, `carlo`, `krabs` |

Les deux VM sont reliées par un réseau interne VirtualBox (IP statique).

<!-- 🖼️ Ajouter ici le schéma d'architecture : docs/architecture.png -->

## ⛓️ Chaîne d'attaque

```mermaid
flowchart LR
    A[🌐 Site web] -->|Recon web| B[👤 bob]
    B -->|Forensique image| C[👤 carlo]
    C -->|Cryptanalyse XOR| D[📦 Archive]
    D -->|Reverse engineering| E[⚙️ Binaire SUID]
    E -->|Privesc| F[🦀 Recette secrète]
```

| # | Étape | Techniques | Faiblesses (CWE) |
|---|---|---|---|
| 0 | Découverte du portail employé | Énumération web (Gobuster), `robots.txt` | CWE-538, CWE-425 |
| 🚩 1 | Compromission de Bob | OSINT, mot de passe prévisible, SSH | CWE-521, CWE-522, CWE-1391 |
| 🚩 2 | Pivot vers Carlo | Métadonnées EXIF, chiffre de Vigenère | CWE-212, CWE-327 |
| 🚩 3 | Message secret | Two-time pad (réutilisation de clé XOR) | CWE-323, CWE-327 |
| 🚩 4 | Crousti-Caisse v0.1 | Reverse engineering (Ghidra) | CWE-656 |
| 🚩 5 | La recette | Bit SUID, privesc Linux, analyse fréquentielle | CWE-250, CWE-732, CWE-798, CWE-327 |

Chaque faille est documentée avec son score **CVSS 3.1** dans le rapport (`docs/`).

## 🧠 Ce que ce projet m'a appris

- **Penser dans les deux camps** : concevoir une infrastructure volontairement vulnérable m'a placé à la fois côté attaquant, pour doser la difficulté de chaque faille (certains secrets faibles exprès, d'autres solides), et côté défenseur, pour verrouiller tout le reste : historique, mots de passe, accès non prévus.
- **Passer de la théorie à la pratique** : Ghidra, Gobuster, SSH, et la mise en réseau de VM sous VirtualBox (réseau interne, IP statique), jusqu'à l'hébergement du site web du serveur.
- **Valider ses propres failles** : développer notre propre binaire (Crousti-Caisse) puis vérifier dans Ghidra qu'il révélait exactement ce qu'on voulait, ni plus ni moins ; et intégrer de la cryptographie à trois endroits différents du scénario.
- **Classer et justifier les vulnérabilités** : rechercher chaque faille, l'associer à ses CWE et argumenter son score CVSS.
- **Transmettre** : seuls deux membres du groupe venaient de la sécurité des systèmes, il a donc fallu expliquer de nombreuses notions au reste de l'équipe.

## 🚀 Lancer le CTF

1. Télécharger `chum-bucket-ctf-v1.0.zip` dans la [dernière release](https://github.com/lemechan/chum-bucket-ctf/releases/latest)
2. Extraire l'archive pour obtenir le fichier `.ova`
3. L'importer dans VirtualBox (*Fichier → Importer un appareil virtuel*)
4. Placer votre Kali sur le **même réseau interne** que la VM
5. Ouvrir le site web du Crabe Croustillant… et bonne chasse 🦀

## 🎥 Résolution

> ⚠️ **SPOILER** — la vidéo montre la solution complète.

[Démo / Résolution complète (42 min)](https://www.youtube.com/watch?v=2EvoOxZz8dY)

## 👥 Équipe

Projet réalisé dans le cadre du cours *Principes de sécurité informatique* (Hénallux, master ASI).
Conception et développement : **Harry De Winter**, **Juane Vanlint**.
