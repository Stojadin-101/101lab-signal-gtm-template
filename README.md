# 101lab Signal : CMP gratuite pour Google Tag Manager

**Le consentement qui fiabilise vos signaux Google et Meta.**

[![Consent Mode v2](https://img.shields.io/badge/Consent%20Mode-v2-E13B53)](https://101-lab.com/signal-consent-mode/)
[![Google Tag Manager](https://img.shields.io/badge/Google%20Tag%20Manager-template-246FDB)](https://101-lab.com/signal-consent-mode/)
[![Licence du template](https://img.shields.io/badge/licence%20du%20template-Apache%202.0-555)](LICENSE)

![101lab Signal, CMP gratuite pour Google Tag Manager](docs/101lab-signal.png)

101lab Signal est une plateforme de gestion du consentement (CMP) gratuite, compatible Google Consent Mode v2. Elle s'installe via un modèle Google Tag Manager, sans toucher au code de votre site, et pose le Consent Mode v2 avant toute balise.

**Page produit, démo et guide d'installation : [101-lab.com/signal-consent-mode](https://101-lab.com/signal-consent-mode/)**

> 101lab Signal n'a aucun lien avec Google Signals (GA4) ni avec Meta Signals Gateway.

## Pourquoi 101lab Signal

Un bandeau de cookies mal branché fausse vos campagnes sans que rien ne se voie :

- **des balises partent trop tôt**, avant que le visiteur ait choisi ;
- **des choix n'arrivent pas** jusqu'à Google ou Meta ;
- **vos campagnes apprennent sur des données partielles.**

101lab Signal pose les valeurs par défaut du Consent Mode v2 dès le déclencheur Consent Initialization, puis transmet le choix du visiteur à Google Tag Manager.

## Fonctionnalités

- Consent Mode v2 posé avant toute balise
- Installation sans code, entièrement dans Google Tag Manager
- Couleurs, logo et police à votre image, sans code
- Valeurs par défaut par pays
- Choix du visiteur mémorisé et réappliqué sans recharger le bandeau
- Mises à jour automatiques des correctifs 2.x, sans modifier le conteneur
- Bandeau accessible
- Léger : environ 9 ko compressé
- Aucun service tiers appelé avant le consentement

## Aperçu

<p align="center">
  <img src="docs/bandeau.png" alt="Bandeau de consentement 101lab Signal : tout accepter, tout refuser ou personnaliser" width="38%">
  &nbsp;&nbsp;
  <img src="docs/preferences.png" alt="Panneau de préférences 101lab Signal : services nécessaires, fonctionnels, d'analyse et marketing" width="45%">
</p>

<p align="center"><sub>Le bandeau, puis le panneau « Personnaliser mes choix ». Paramètres par défaut, aux couleurs de 101lab.</sub></p>

## Installation

1. Ajouter le modèle « 101lab Signal - Consent Mode v2 » depuis la galerie de modèles de la communauté, ou importer `template.tpl`.
2. Créer une balise avec ce modèle et renseigner au minimum l'URL de la politique de confidentialité.
3. Déclencheur : **Consent Initialization - All Pages**.
4. Tester en mode Aperçu avant de publier le conteneur.

Guide d'installation : [101-lab.com/signal-consent-mode](https://101-lab.com/signal-consent-mode/#installation)

## Réglages

- **Consent Mode :** pays où le bandeau s'affiche, `wait_for_update`, `ads_data_redaction`, `url_passthrough`.
- **Apparence :** logo, couleurs, police, lien « Powered by 101lab ».
- **Textes :** surtitre, titre et introduction du bandeau.
- **Cookies :** tableau des cookies par catégorie.
- **Configuration avancée :** JSON.

## Fonctionnement du template

- Pose les valeurs par défaut du Consent Mode v2 :
  - refusé dans les pays configurés (par défaut EEE, Royaume-Uni, Suisse, Serbie) ;
  - accordé ailleurs ;
  - `security_storage` toujours accordé.
- Réapplique le choix déjà mémorisé du visiteur, sans recharger le bandeau.
- Sinon, charge le bandeau 101lab Signal depuis `cdn.101-lab.com`, à l'adresse canal de la version 2. C'est le seul script injecté.

## Versions

| Version | Script chargé |
|---|---|
| 2.0.2 et suivantes (2.x) | `https://cdn.101-lab.com/signal/2/101lab-signal.min.js` (adresse canal : toujours la dernière version 2.x) |
| 2.0.1 | `https://cdn.101-lab.com/signal/2.0.1/101lab-signal.min.js` |
| 2.0.0 | `https://cdn.101-lab.com/signal/2.0.0/101lab-signal.min.js` |

## Installation et vérification par un expert

101lab Signal est gratuit. Si vous préférez le faire installer et vérifier (Consent Mode, balises Google et Meta, mode Aperçu), [101lab](https://101-lab.com/signal-consent-mode/) propose ce service, ainsi qu'un diagnostic gratuit de 20 minutes de votre tracking.

## English

**101lab Signal is a free consent management platform (CMP) for Google Tag Manager.** It installs as a GTM template with no code changes, sets Google Consent Mode v2 before any tag fires, and keeps your Google and Meta signals reliable. Product page and setup guide: [101-lab.com/signal-consent-mode](https://101-lab.com/signal-consent-mode/).

## Licence

Le code du template est sous licence Apache 2.0 (voir `LICENSE`). Le script du bandeau chargé par le template est la propriété de 101lab.
