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

<img width="606" height="238" alt="git" src="https://github.com/user-attachments/assets/66871eb8-dc93-4774-a9a4-db41a60fb99a" />


## 2. WebStorm
### Installation

1. Ouvrir la [page officielle de téléchargement de WebStorm](https://www.jetbrains.com/webstorm/download/?section=windows).
2. Télécharger l’installateur correspondant au caractéristiques de l’ordinateur.
3. Exécuter le fichier et suivre l’assistant d’installation.
4. Lancer WebStorm et compléter les étapes d’activation proposées au premier démarrage.

### Vérification

Ouvrir **Help → About** dans WebStorm pour consulter sa version.

**Résultat obtenu :**

<img width="492" height="334" alt="webstorm" src="https://github.com/user-attachments/assets/3f705dca-702c-434d-b1d3-8be7513ea5cb" />

## 3. Node.js

### Installation

1. Depuis le [site officiel Node.js](https://nodejs.org/en/download), Télécharger l’installateur correspondant au caractéristiques de l’ordinateur.
2. Exécuter le fichier et suivre l’assistant d’installation.

### Vérification

```powershell
node --version
```

**Résultat obtenu :**

<img width="598" height="227" alt="node" src="https://github.com/user-attachments/assets/ac586806-f0c2-4470-abe4-7d2c929d58bc" />

## 4. npm

npm est fourni avec l’installateur de Node.js ; il n’est donc généralement pas nécessaire de l’installer séparément.

### Vérification

```powershell
npm --version
```

**Résultat obtenu :**

<img width="587" height="217" alt="npm" src="https://github.com/user-attachments/assets/52bf073f-1f44-4041-98d2-c69cc2bddc18" />
