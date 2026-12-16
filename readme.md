# Au fil des visites

Site de visites réalisé avec [Hugo](https://gohugo.io/). Les textes se trouvent
dans `content/` et le thème dans `themes/nibble/`.

## Installer Hugo sur Fedora Workstation

Dans un terminal :

```bash
sudo dnf install hugo
hugo version
```

Le paquet Fedora peut fournir une version différente de celle utilisée pour la
publication : le workflow GitHub Actions utilise actuellement Hugo Extended
0.134.2. En cas de différence de rendu ou d'erreur, vérifier les versions avant
de publier.

## Prévisualiser le site

Depuis le dossier du projet :

```bash
cd ~/Projects/au_fil_des_visites
hugo server -D
```

Ouvrir l'adresse indiquée par Hugo, normalement
<http://localhost:1313/au_fil_des_visites/>. Le serveur actualise le site
lorsque les fichiers changent. L'option `-D` inclut les brouillons dans la
prévisualisation ; ils ne sont pas publiés par la configuration habituelle.

Laisser le terminal ouvert pendant la visite et appuyer sur `Ctrl+C` pour
arrêter le serveur. Si la connexion est refusée, vérifier que le serveur est
toujours actif. Si le port 1313 est déjà occupé, consulter l'adresse affichée
par Hugo ou arrêter l'autre serveur avant de relancer la commande.

## Publier

Le site est publié à l'adresse
<https://olivierhuet.github.io/au_fil_des_visites/> par GitHub Actions. Un
envoi de commits vers la branche `master` déclenche le workflow
[hugo.yml](.github/workflows/hugo.yml), qui construit le site puis le déploie
sur GitHub Pages.

1. Vérifier les modifications avec `git status` et la prévisualisation locale.
2. Ajouter et committer les fichiers souhaités, puis envoyer les commits sur
   `master` avec `git push origin master`.
3. Vérifier le résultat dans l'onglet **Actions** du dépôt GitHub. Le workflow
   peut aussi y être lancé manuellement avec **Run workflow**.

Dans les paramètres du dépôt, **Settings → Pages**, la source de publication
doit être réglée sur **GitHub Actions**.

Le dossier `public/` contient des fichiers générés et est actuellement suivi
par Git. Le serveur ou une génération locale peut les modifier : examiner
`git status` avant le commit et ne pas ajouter de modifications involontaires.
Le workflow génère également le site pour son déploiement.

## Parcours Perret

Le contenu de `content/2025-08-Perret_Le_Havre/` suit le
[brouillon centré sur les objets](_documentation/Brouillon_recit_Perret_Objets.md) :
une ouverture, quatre objets et une conclusion. Le champ `weight` fixe l'ordre
des six étapes dans le sommaire et la navigation Nibble.

Les mises en page locales `layouts/_default/perret.html` et
`layouts/_default/perret-index.html` conservent l'habillage du thème et ajoutent
les légendes ainsi qu'un sommaire, sans modifier les autres visites. Les textes
alternatifs des images et leurs légendes sont définis dans les métadonnées
`resources` de chaque page.

Les images publiées sont des copies WebP allégées, sans métadonnées EXIF.
Les originaux restent dans `_documentation/`. Les variantes générées de
l'armoire à linge et du plateau à fromage sont explicitement signalées dans
leurs légendes ; les autres images sont des photographies de visite.
