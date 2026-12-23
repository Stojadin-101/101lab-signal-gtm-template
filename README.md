# 101lab Signal : CMP gratuite pour Google Tag Manager

**Le consentement qui fiabilise vos signaux Google et Meta.**

Français | [English](#english)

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
- Bandeau en français ou en anglais, selon la langue de la page
- Choix du visiteur mémorisé et réappliqué, sans réafficher le bandeau
- Modification ou retrait du consentement : bouton « Gérer mes cookies » sur la page de politique de confidentialité, sans rien ajouter au site
- Mises à jour automatiques des correctifs 2.x, sans modifier le conteneur
- Bandeau accessible
- Léger : environ 13 ko compressé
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
- **Modification du choix :** option « Permettre au visiteur de modifier son choix », position du bouton « Gérer mes cookies » et distance du bas de l'écran sur mobile.
- **Apparence :** logo, couleurs, police, lien « Powered by 101lab ».
- **Langue et textes :** langue du bandeau (automatique, français ou anglais), surtitre, titre et introduction.
- **Cookies :** tableau des cookies par catégorie.
- **Configuration avancée :** JSON, par exemple pour un texte différent par langue (`translations`).

### Langue du bandeau

En automatique, le bandeau s'affiche en français si l'attribut `lang` de la page commence par `fr`, et en anglais pour toute autre langue. Sans attribut `lang`, c'est la langue du navigateur qui compte. La langue peut aussi être imposée dans la balise.

### Modifier ou retirer son consentement

Un bouton « Gérer mes cookies » s'affiche en bas de la page de politique de confidentialité indiquée dans la balise, et seulement sur elle. Il rouvre les préférences avec le choix actuel. Pour proposer aussi un lien ailleurs, par exemple en pied de page (facultatif) :

```html
<a href="#101lab-signal">Gérer mes cookies</a>
```

## Fonctionnement du template

- Pose les valeurs par défaut du Consent Mode v2 :
  - refusé dans les pays configurés (par défaut EEE, Royaume-Uni, Suisse, Serbie) ;
  - accordé ailleurs ;
  - `security_storage` toujours accordé.
- Réapplique le choix déjà mémorisé du visiteur : le bandeau ne s'affiche pas.
- Charge le script 101lab Signal depuis `cdn.101-lab.com`, à l'adresse canal de la version 2. C'est le seul script injecté. Si un choix est mémorisé, il sert seulement à le modifier ; il n'est pas chargé si cette option est décochée.

## Versions

| Version | Script chargé |
|---|---|
| 2.0.2 et suivantes (2.x) | `https://cdn.101-lab.com/signal/2/101lab-signal.min.js` (adresse canal : toujours la dernière version 2.x) |
| 2.0.1 | `https://cdn.101-lab.com/signal/2.0.1/101lab-signal.min.js` |
| 2.0.0 | `https://cdn.101-lab.com/signal/2.0.0/101lab-signal.min.js` |

## Installation et vérification par un expert

101lab Signal est gratuit. Si vous préférez le faire installer et vérifier (Consent Mode, balises Google et Meta, mode Aperçu), [101lab](https://101-lab.com/signal-consent-mode/) propose ce service, ainsi qu'un diagnostic gratuit de 20 minutes de votre tracking.

## Licence

Le code du template est sous licence Apache 2.0 (voir `LICENSE`). Le script du bandeau chargé par le template est la propriété de 101lab.

## English

**101lab Signal is a free consent management platform (CMP) for Google Tag Manager. Consent that keeps your Google and Meta signals reliable.**

It is compatible with Google Consent Mode v2, installs as a Google Tag Manager template without touching your website's code, and sets Consent Mode v2 before any tag fires.

**Product page: [101-lab.com/signal-consent-mode](https://101-lab.com/signal-consent-mode/)** (in French)

> 101lab Signal is not affiliated with Google Signals (GA4) or Meta Signals Gateway.

### Why 101lab Signal

A poorly connected cookie banner distorts your campaigns without anyone noticing:

- **tags fire too early**, before the visitor has made a choice;
- **some choices never reach** Google or Meta;
- **your campaigns learn from partial data.**

101lab Signal sets the Consent Mode v2 defaults on the Consent Initialization trigger, then passes the visitor's choice to Google Tag Manager.

### Features

- Consent Mode v2 set before any tag
- No-code installation, entirely in Google Tag Manager
- Your own colours, logo and font, without code
- Default consent values by country
- Banner in English or French, depending on the page language
- Visitor's choice stored and reapplied, without showing the banner again
- Change or withdraw consent: "Manage cookies" button on the privacy policy page, with nothing to add to the website
- Automatic 2.x updates, without editing the container
- Accessible banner
- Lightweight: about 13 kB compressed
- No third-party service called before consent

### Preview

<p align="center">
  <img src="docs/banner-en.png" alt="101lab Signal consent banner: accept all, reject all or customise" width="38%">
  &nbsp;&nbsp;
  <img src="docs/preferences-en.png" alt="101lab Signal preferences panel: necessary, functional, analytics and marketing services" width="45%">
</p>

<p align="center"><sub>The banner, then the "Customise my choices" panel. Default settings, in 101lab's colours.</sub></p>

### Installation

1. In Google Tag Manager, add the "101lab Signal - Consent Mode v2" template from the Community Template Gallery, or import `template.tpl` (Templates > Tag Templates > New, then the ⋮ menu > Import).
2. Create a tag with this template and enter at least the URL of your privacy policy.
3. Trigger: **Consent Initialization - All Pages**.
4. Test in Preview mode before publishing the container.

The banner is available in English and French. The settings in the template are currently labelled in French; the table below translates them.

### Settings

| Setting (label in the template) | What it does |
|---|---|
| URL de la politique de confidentialité | Privacy policy URL (required). The "Manage cookies" button appears on this page. |
| Pays où le bandeau s'affiche | Countries where consent is denied by default and the banner is shown (2-letter codes). Leave empty for all countries. |
| wait_for_update (ms) | How long Google tags wait for the visitor's choice. |
| Activer ads_data_redaction | Redacts ad identifiers when `ad_storage` is denied. |
| Activer url_passthrough | Passes gclid/dclid through URLs without cookies. |
| Permettre au visiteur de modifier son choix | Lets visitors change their choice ("Manage cookies" button and links). |
| Position du bouton « Gérer mes cookies » | Button position: bottom left (default) or bottom right. |
| Distance du bouton au bas de l'écran sur mobile (px) | Button distance from the bottom of the screen on mobile. Increase it if your website has a fixed bottom bar. |
| Apparence | Appearance: logo, colours, font, "Powered by 101lab" link. |
| Langue du bandeau | Banner language: automatic, French or English. |
| Surtitre, Titre du bandeau, Texte d'introduction | Banner eyebrow, title and introduction. Leave empty for the default text. |
| Cookies et traceurs affichés | Cookies shown in the preferences panel: name, category, duration in months, description. |
| Configuration avancée | Advanced configuration, as JSON. |

### Banner language

In automatic mode, the banner is in French if the page's `lang` attribute starts with `fr`, and in English for any other language. Without a `lang` attribute, the browser language is used. You can also force English or French in the tag.

Text entered in the tag is shown in every language. For different text in each language, use `translations` in the advanced configuration:

```json
{
  "translations": {
    "fr": { "texts": { "primary": { "title": "Vos données, vos choix" } } },
    "en": { "texts": { "primary": { "title": "Your data, your choices" } } }
  }
}
```

### Changing or withdrawing consent

A "Manage cookies" button appears at the bottom of the privacy policy page entered in the tag, and only on that page. It reopens the preferences with the current choice. To offer a link elsewhere as well, such as in the footer (optional):

```html
<a href="#101lab-signal">Manage cookies</a>
```

### How the template works with Consent Mode v2

- It sets the Consent Mode v2 default values:
  - denied in the configured countries (by default the EEA, the United Kingdom, Switzerland and Serbia);
  - granted elsewhere;
  - `security_storage` always granted.
- It reapplies the visitor's stored choice: the banner is not shown.
- It loads the 101lab Signal script from `cdn.101-lab.com`, at the version 2 channel URL. This is the only script injected. When a choice is already stored, the script is only used to change it, and it is not loaded if that option is unticked.
- When the visitor chooses, it sends a Consent Mode update and the `101lab_signal_update` event to the data layer. The choice is stored for 90 days in a first-party cookie.

### Licence

The template code is licensed under Apache 2.0 (see `LICENSE`). The banner script loaded by the template is the property of 101lab.
