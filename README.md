# 400 Noir Taches — Site hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 400_Noir_Taches »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/400_Noir_Taches/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | sous-dossiers (non versionnés) : 2 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site statique HTML/CSS/JS pur de Pascal Delfosse. Navigable hors-ligne via `file://`.

## Ouverture

Double-cliquez sur `index.html` a la racine. Aucune installation. Aucun serveur. Aucune connexion Internet requise.

## Structure

```
/
|-- index.html                      Accueil racine
|-- README.md
|-- image/Noir_Taches_Jpg_A/
|     |-- index.html
|     |-- page-2.html ... page-4.html
|     `-- 200 fichier(s) image
|-- image/Noir_Taches_Jpg_B/
|     |-- index.html
|     |-- page-2.html ... page-4.html
|     `-- 200 fichier(s) image
|-- musique/
|     |-- index.html
|     `-- 7 fichier(s) audio
```

## Fonctionnalites

- **Trois menus** sur chaque page : menu principal Pascal (11 entrees), menu social (Pinterest, Flickr, Tumblr, X, YouTube), barre d'outils (Musique, Police, Accueil, Mode clair/sombre).
- **Lightbox** : clic sur une image = plein ecran, fleches clavier pour naviguer, Echap pour fermer.
- **Persistance** : police et theme memorises via `localStorage` (5 polices cycliques, thermes clair/sombre).
- **Lecteur musique** : ouvre `/musique/index.html` dans une fenetre dediee, l'audio continue entre les pages.
- **Pagination** : galeries scindees par tranches de 50 medias.

## Ressources externes

Les feuilles de style et icones distants (filedn.eu) enrichissent l'affichage si disponibles, mais echouent silencieusement (`onerror="this.remove()"`). Le site reste 100 % fonctionnel sans Internet : CSS et JS critiques sont integres en ligne dans chaque page.

**Scripts distants exclus apres audit pre-flight** :
- `script.js` : installe un `MutationObserver` non borne sur `document.documentElement` (boucle infinie potentielle, viole les regles JS internes).
- `menu.js` : ecrase `header.innerHTML`, detruirait les boutons de la barre d'outils.

## Recapitulatif

- Pages HTML produites : **10**
- Medias indexes : **407**
- Collections : **3**

## Notes

Ouverture des liens externes dans un nouvel onglet (`target="_blank" rel="noopener"`). Le centrage des trois menus est verrouille par trois mecanismes superposes : CSS `!important`, attributs `style=` inline, et un script JS one-shot au `DOMContentLoaded` via `setProperty`.
