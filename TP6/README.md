# TP6 : Jekyll, site des CIM Days 2027

> 📄 **[Compte rendu (PDF)](Rapport_TP6_LOREL_Guillaume.pdf)**

Site statique généré avec Jekyll : layouts, includes, Liquid et fichiers de données YAML.

## Lancer le site

Prérequis : Ruby (avec le DevKit sous Windows) et Bundler.

```
cd TP6
bundle install
bundle exec jekyll serve
```

Le site est ensuite disponible sur http://127.0.0.1:4000. Pour générer le site dans `_site/` sans serveur :

```
bundle exec jekyll build
```
