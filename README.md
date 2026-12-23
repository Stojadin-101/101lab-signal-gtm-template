# 101lab Signal: free CMP for Google Tag Manager

**Consent that keeps your Google and Meta signals reliable.**

[![Consent Mode v2](https://img.shields.io/badge/Consent%20Mode-v2-E13B53)](https://101-lab.com/signal-consent-mode/)
[![Google Tag Manager](https://img.shields.io/badge/Google%20Tag%20Manager-template-246FDB)](https://101-lab.com/signal-consent-mode/)
[![Template licence](https://img.shields.io/badge/template%20licence-Apache%202.0-555)](LICENSE)

![101lab Signal, free CMP for Google Tag Manager](docs/101lab-signal.png)

101lab Signal is a free consent management platform (CMP), compatible with Google Consent Mode v2. It installs as a Google Tag Manager template without touching your website's code and sets Consent Mode v2 before any tag fires.

**Product page: [101-lab.com/signal-consent-mode](https://101-lab.com/signal-consent-mode/)** (in French)

> 101lab Signal is not affiliated with Google Signals (GA4) or Meta Signals Gateway.

## Why 101lab Signal

A poorly connected cookie banner distorts your campaigns without anyone noticing:

- **tags fire too early**, before the visitor has made a choice;
- **some choices never reach** Google or Meta;
- **your campaigns learn from partial data.**

101lab Signal sets the Consent Mode v2 defaults on the Consent Initialization trigger, then passes the visitor's choice to Google Tag Manager.

## Features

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

## Preview

<p align="center">
  <img src="docs/banner.png" alt="101lab Signal consent banner: accept all, reject all or customise" width="38%">
  &nbsp;&nbsp;
  <img src="docs/preferences.png" alt="101lab Signal preferences panel: necessary, functional, analytics and marketing services" width="45%">
</p>

<p align="center"><sub>The banner, then the "Customise my choices" panel. Default settings, in 101lab's colours.</sub></p>

## Installation

1. In Google Tag Manager, add the "101lab Signal - Consent Mode v2" template from the Community Template Gallery, or import `template.tpl` (Templates > Tag Templates > New, then the ⋮ menu > Import).
2. Create a tag with this template and enter at least the URL of your privacy policy.
3. Trigger: **Consent Initialization - All Pages**.
4. Test in Preview mode before publishing the container.

The banner is available in English and French. The settings in the template are currently labelled in French; the table below translates them.

## Settings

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

## Banner language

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

## Changing or withdrawing consent

A "Manage cookies" button appears at the bottom of the privacy policy page entered in the tag, and only on that page. It reopens the preferences with the current choice. To offer a link elsewhere as well, such as in the footer (optional):

```html
<a href="#101lab-signal">Manage cookies</a>
```

## How the template works with Consent Mode v2

- It sets the Consent Mode v2 default values:
  - denied in the configured countries (by default the EEA, the United Kingdom, Switzerland and Serbia);
  - granted elsewhere;
  - `security_storage` always granted.
- It reapplies the visitor's stored choice: the banner is not shown.
- It loads the 101lab Signal script from `cdn.101-lab.com`, at the version 2 channel URL. This is the only script injected. When a choice is already stored, the script is only used to change it, and it is not loaded if that option is unticked.
- When the visitor chooses, it sends a Consent Mode update and the `101lab_signal_update` event to the data layer. The choice is stored for 90 days in a first-party cookie.

## Versions

| Version | Script loaded |
|---|---|
| 2.0.2 and later (2.x) | `https://cdn.101-lab.com/signal/2/101lab-signal.min.js` (channel URL: always the latest 2.x version) |
| 2.0.1 | `https://cdn.101-lab.com/signal/2.0.1/101lab-signal.min.js` |
| 2.0.0 | `https://cdn.101-lab.com/signal/2.0.0/101lab-signal.min.js` |

## Expert installation and review

101lab Signal is free. If you would rather have it installed and checked for you (Consent Mode, Google and Meta tags, Preview mode), [101lab](https://101-lab.com/signal-consent-mode/) offers this service, as well as a free 20-minute review of your tracking.

## Licence

The template code is licensed under Apache 2.0 (see `LICENSE`). The banner script loaded by the template is the property of 101lab.
