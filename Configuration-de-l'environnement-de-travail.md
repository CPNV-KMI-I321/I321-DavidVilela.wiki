# Configuration de l’environnement de travail

Cette page décrit l’installation des logiciels nécessaires au cours I321.

| Logiciel | Version | Role|
|---|---|---|
| [Git SCM](https://git-scm.com/) | 2.51.0 ou ultérieure | VCS - Version Control System |
| [WebStorm](https://www.jetbrains.com/webstorm/download/?section=windows) | 2025.2 ou ultérieure | IDE - Integrated Development Environment |
| [Node.js](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) | 22.18.0 ou ultérieure | Framework js |
| [npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) | 11.5.2 ou ultérieure | Gestion de dépendances pour Java script |

## 1. Git

### Installation

1. Ouvrir le [site officiel Git SCM](https://git-scm.com/) et choisir le téléchargement pour **Windows**.
2. Télécharger et lancer l’installateur.

### Vérification

```powershell
git --version
```

**Résultat obtenu :**

<img width="606" height="238" alt="git" src="https://github.com/user-attachments/assets/bdbcc774-1cb3-4c6b-baa5-66ba55270bb4" />

## 2. WebStorm
### Installation

1. Ouvrir la [page officielle de téléchargement de WebStorm](https://www.jetbrains.com/webstorm/download/?section=windows).
2. Télécharger l’installateur correspondant au caractéristiques de l’ordinateur.
3. Exécuter le fichier et suivre l’assistant d’installation.
4. Lancer WebStorm et compléter les étapes d’activation proposées au premier démarrage.

### Vérification

Ouvrir **Help → About** dans WebStorm pour consulter sa version.

**Résultat obtenu :**

<img width="492" height="334" alt="webstorm" src="https://github.com/user-attachments/assets/ec4f35c9-85a2-4238-829d-fdb8d585270e" />

## 3. Node.js

### Installation

1. Depuis le [site officiel Node.js](https://nodejs.org/en/download), Télécharger l’installateur correspondant au caractéristiques de l’ordinateur.
2. Exécuter le fichier et suivre l’assistant d’installation.

### Vérification

```powershell
node --version
```

**Résultat obtenu :**

<img width="598" height="227" alt="node" src="https://github.com/user-attachments/assets/32989ce4-3710-4a48-84e7-8a63628c3557" />

## 4. npm

npm est fourni avec l’installateur de Node.js ; il n’est donc généralement pas nécessaire de l’installer séparément.

### Vérification

```powershell
npm --version
```

**Résultat obtenu :**

<img width="587" height="217" alt="npm" src="https://github.com/user-attachments/assets/13800dbc-9c68-4834-8cc7-7a91ca455c56" />