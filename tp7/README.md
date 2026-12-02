# TP7 : livraison du site des CIM Days 2027 au client

> 📄 **[Présentation de l'avancement (PDF)](Presentation_TP7_LOREL_Guillaume.pdf)** · 📘 **[Guide utilisateur (PDF)](Guide_utilisateur_TP7_LOREL_Guillaume.pdf)** · 🎬 **[Tutoriel vidéo](Video_TP7_LOREL_Guillaume.mp4)**

Suite du TP6 (site Jekyll). Nouveauté : la page **Participants**, générée à partir de `_data/participants.yml` avec une boucle Liquid et accessible depuis le menu.

| Livrable | Contenu |
| --- | --- |
| Présentation | Captures des pages, fonctionnalités, organisation du site (partie I) |
| Guide utilisateur | Maintenance du site (partie II), possibilités et limites face à Angular (partie V) |
| Tutoriel vidéo | Création de la page Participants : fichier YAML, layout, boucle Liquid, lien dans le menu (partie III) |
| Projet final | Ce dossier |

## Lancer le site

Prérequis : Ruby (avec le DevKit sous Windows) et Bundler.

```
cd tp7
bundle install
bundle exec jekyll serve
```

Le site est ensuite disponible sur http://127.0.0.1:4000. Pour générer le site dans `_site/` sans serveur :

```
bundle exec jekyll build
```
