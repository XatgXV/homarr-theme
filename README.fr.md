<p align="right"><a href="README.md">English</a> | <b>Français</b></p>

<h1 align="center">Homarr Glass</h1>
<p align="center"><b>Un thème bleu « liquid glass » pour <a href="https://homarr.dev">Homarr</a> 2.x &mdash; avec un mode sombre <i>et</i> un mode clair complets.</b></p>

<p align="center">
  <img alt="Licence MIT" src="https://img.shields.io/badge/licence-MIT-1f86d6?style=flat-square">
  <img alt="Homarr 2.x" src="https://img.shields.io/badge/Homarr-2.x-38a0e8?style=flat-square">
  <img alt="Sombre et clair" src="https://img.shields.io/badge/mode-sombre%20%2B%20clair-0a3454?style=flat-square">
  <img alt="CSS pur" src="https://img.shields.io/badge/CSS-pur-5ec4f5?style=flat-square">
</p>

<p align="center"><img src="screenshots/hero.png" alt="Homarr Glass - sombre et clair" width="100%"></p>

## Fonctionnalités

- **Look « verre liquide »** : tuiles givrées, floutées et arrondies, avec de doux reflets, dans une palette bleu profond.
- **Deux modes complets** : un mode sombre lumineux et un mode clair calme et contrasté (texte bleu marine sur verre givré bleu-gris, sans blanc agressif).
- **Toute l'interface est couverte**, pas seulement le dashboard : tuiles et conteneurs, mode édition et panneaux d'édition, fenêtres modales, recherche Spotlight, pages d'administration, éditeur de thème et créateur de widgets personnalisés.
- **CSS pur, sans build ni JavaScript.** Un seul fichier, chargé avec une seule ligne.
- **Sans risque** : supprime la ligne et tu retrouves Homarr d'origine.

## Captures d'écran

| Sombre | Clair |
| :---: | :---: |
| <img src="screenshots/dashboard-dark.png"> | <img src="screenshots/dashboard-light.png"> |
| <img src="screenshots/spotlight-dark.png"> | <img src="screenshots/spotlight-light.png"> |

## Installation (environ 1 minute)

1. Dans Homarr, ouvre **Gérer &rarr; Paramètres &rarr; Thème** (<code>/manage/settings/theme</code>).
2. Clique sur **CSS personnalisé** (*Custom CSS*) et colle cette ligne :

~~~css
@import url("https://cdn.jsdelivr.net/gh/XatgXV/homarr-theme@main/theme.css");
~~~

3. Clique sur **Sauvegarder le thème**, puis recharge la page.

> **Astuce : fige une version.** <code>@main</code> suit toujours les dernières modifications (le cache du CDN peut durer quelques heures). Pour un rendu stable, utilise un tag ou un commit, par exemple <code>@v1.0.2</code>.

Une version minifiée (même rendu, fichier plus léger) est aussi disponible : <code>https://cdn.jsdelivr.net/gh/XatgXV/homarr-theme@v1.0.2/theme.min.css</code>

### Réglages recommandés

Dans le même éditeur de thème :

| Réglage | Valeur |
| --- | --- |
| Accent principal | <code>#1f86d6</code> |
| Accent secondaire | <code>#38a0e8</code> |
| Police du corps | <code>Inter, "SF Pro Display", system-ui, -apple-system, sans-serif</code> |

### Passer du sombre au clair

Utilise le sélecteur de mode de Homarr (menu de ton avatar, ou le bouton Clair/Sombre de l'éditeur de thème). Le thème suit automatiquement : le mode clair ne s'active que lorsque Homarr est en mode clair, donc le mode sombre n'est jamais affecté.

### Langue

Le thème ne change que l'apparence : la langue de l'interface se règle dans Homarr (tes préférences), le thème fonctionne dans toutes les langues.

### Hors ligne / auto-hébergé

Tu ne veux pas de CDN ? Télécharge <a href="theme.css">theme.css</a> et colle son **contenu complet** dans la zone CSS personnalisé à la place de la ligne <code>@import</code>.

## Compatibilité

- Homarr **2.x** (basé sur Mantine 7). Testé sur une instance auto-hébergée avec : horloge, météo, calendrier, bloc-notes, santé du système, conteneurs Docker, serveur multimédia, demandes média, clients de téléchargement, gestionnaire d'indexeurs, tuiles d'apps, widgets personnalisés.
- Homarr 1.x utilise un autre balisage et n'est **pas** supporté.
- Les noms de classes de Homarr peuvent changer entre versions : si quelque chose cloche après une mise à jour, ouvre une issue avec une capture.

## Dépannage

- **Rien n'a changé** : recharge sans cache (Ctrl+F5) et vérifie que la ligne est bien enregistrée. Un bloqueur de contenu peut aussi bloquer <code>cdn.jsdelivr.net</code>.
- **Ancien rendu** : tu es probablement sur un <code>@main</code> en cache ; fige un commit ou attends le rafraîchissement du CDN.
- **Une couleur illisible dans un widget** : ouvre une issue avec une capture et le nom du widget.

## Contribuer

Les issues et pull requests sont les bienvenues, surtout les captures de widgets qui ne rendent pas encore bien.

## Avertissement

Thème communautaire non officiel, sans lien avec le projet Homarr.

## Crédits

Créé par [XatgXV](https://github.com/XatgXV), **featuring [Claude](https://claude.ai) d'Anthropic** comme co-designer et binôme de code CSS.

## Licence

[MIT](LICENSE)
