# Twitterminal

Twitterminal est un CLI permettant d'utiliser Twitter depuis son terminal, tout en ayant la possibilité d'utiliser des comptes développeurs (ou compte utilisateur/régulier), sans jamais avoir à sortir du terminal.

## Installation

> [Node.js](https://nodejs.org/) v15 ou plus nécessaire
> [Git](https://git-scm.com/) nécessaire dans l'installation manuelle

**Installer avec npm *(recommendé)* :**

```bash
npm install --global twitterminal
```

**Installer manuellement :**

```bash
git clone https://github.com/johan-perso/twitterminal.git
cd twitterminal
npm install
npm link
```

## Arguments

Vous pouvez démarrer Twitterminal avec certains arguments pour en modifier son comportement, les arguments doivent être placer après la commande (exemple, `twitterminal <arguments>`.

| Nom                     | Utilité                                              |
|-------------------------|------------------------------------------------------|
| `--version`             | Affiche la version utilisée par Twitterminal         |
| `--cp`                  | Affiche le chemin local de la configuration du CLI   |
| `--debug`               | Affiche des informations en plus à certains moments  |
| `tweet`                 | Lance directement le menu d'écriture d'un tweet      |
| `thread`                | Lance directement le menu de création d'un thread    |
| `config`                | Ouvre le fichier de configuration                    |
| `timeline`              | Affiche la timeline (raccourci)                      |
| `profil`                | Permet d'afficher le profil de quelqu'un             |
| `search`                | Lance le menu de recherche d'utilisateurs/tweets     |
| `mass-follow`           | Effectue des follows en masse ([voir plus](https://github.com/johan-perso/twitterminal/wiki/Actions-de-masse))            |
| `mass-like`             | Effectue des likes en masse ([voir plus](https://github.com/johan-perso/twitterminal/wiki/Actions-de-masse))              |
| `mass-rt`               | Effectue des RTs en masse ([voir plus](https://github.com/johan-perso/twitterminal/wiki/Actions-de-masse))                |
| `mass-comment`          | Publie des commentaires en masse [voir plus](https://github.com/johan-perso/twitterminal/wiki/Actions-de-masse))         |