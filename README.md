# 20-debian

Dépôt tierce [deb-get](https://github.com/deb-get/deb-get) : 49 recettes d'applications
**distribuées en paquets .deb**.

Le dépôt jumeau [20-portable](https://github.com/M-Rick/20-portable) regroupe les
applications autonomes (AppImages, binaires).

## Structure

deb-get (0.4.7 et plus) attend exactement cette disposition :

- `manifest` à la racine : ligne 1 = URL de ce dépôt, puis les slugs (un par ligne) ;
- `20-debian/packages/<slug>` : une formule par application.

Le sous-dossier portant le même nom que le fichier `.repo` est imposé par deb-get :
les recettes sont servies via l'archive GitHub filtrée par
`tar --wildcards "*/20-debian*/packages/*" --strip-components=3`.

## Utilisation

``` bash
echo "https://raw.githubusercontent.com/M-Rick/20-debian/main" | sudo tee /etc/deb-get/20-debian.repo
sudo deb-get update
deb-get install <slug>
```

## Maintenance

La source de vérité est `notes.md`, à la racine du projet local (hors dépôt).
Chaque bloc de code du manifeste et des formules s'y trouve numéroté dans l'ordre
du manifeste : le k-ième bloc `bash` correspond au k-ième slug.

Régénération du manifeste :

````
awk '/^``` text$/{n++; f=(n==1); next} /^```$/{f=0} f' notes.md | awk 'NF' > 20-debian/manifest
````

Régénération de la formule du k-ième slug (k = position dans le manifeste) :

````
awk -v idx=K '/^``` bash$/{n++;p=(n==idx);next} /^```$/{p=0} p' notes.md > 20-debian/20-debian/packages/<slug>
````

Après toute modification : commit, push, puis `sudo deb-get update` sur les machines.
