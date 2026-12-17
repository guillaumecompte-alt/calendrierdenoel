# Calendrier de l'Avent

Calendrier de l'Avent interactif pour la classe : 11 énigmes mathématiques (inspirées du concours Kangourou), une page de lettres et d'indices, puis le coffre de Noël à ouvrir avec trois mots de passe et un code à trois chiffres.

Site : https://calendrierdenoel.outilotheque.fr

## Contenu

- `public/index.html` : toute l'application (HTML, CSS et JavaScript dans un seul fichier, sans dépendance).
- `wrangler.jsonc` : configuration du Worker Cloudflare (fichiers statiques du dossier `public`).

## Espace enseignant

Le lien « Espace enseignant », en bas de page, permet de choisir chaque année le jour de chacune des 11 énigmes. Le réglage est gardé dans le navigateur de l'ordinateur qui projette le calendrier.

## Déployer

Le Worker Cloudflare `calendrierdenoel` lit `public/index.html` directement sur GitHub, à une version figée (identifiant de commit complet), et la met en cache. Pour mettre le site à jour : pousser la modification sur `main`, puis changer l'identifiant de commit (`SHA`) dans le code du Worker.

Autre possibilité, avec Wrangler (fichiers statiques du dossier `public`) :

```bash
npx wrangler deploy
```
