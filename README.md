# Diaporama restaurants — Scalian

Site statique, sans framework ni dépendances NPM. 7 écrans : accueil + 6 restaurants.

## Déploiement Vercel
1. Décompresser l'archive et placer son contenu dans un dépôt Git.
2. Importer le dépôt dans Vercel (Framework preset : Other).
3. Laisser `vercel.json` définir le build (`npm run build`) et le dossier de sortie (`dist`). Déployer.

Ou, avec la CLI Vercel, depuis ce dossier : `npx vercel --prod`.

## Local
- `npm run build` récupère les photos, vérifie leur signature JPEG/PNG/WebP et les encode en base64 dans `dist/index.html`. Ouvrir ce fichier : il n'a besoin d'aucune connexion pour afficher les photos intégrées.
- `npm run preview` produit `index.html` avec les photos locales intégrées et les liens distants pour les autres photos.
- `npm run build -- --offline` permet un build sans réseau, avec seulement les photos déjà présentes localement.

## Remplacer / ajouter des photos
Placer ses propres fichiers autorisés dans le dossier `assets/<id>`, où `<id>` est l’identifiant du restaurant dans `restaurants.json`. Les nommer `01.jpg`, `02.jpg`, `03.jpg` (PNG et WebP acceptés). Ils sont prioritaires par rapport aux liens du fichier `restaurants.json`. Relancer le build.

La Closerie et Il Basilico utilisent chacun trois photos locales, dont les sources figurent dans `restaurants.json`. Les liens de Coquille correspondent à des photos de sa fiche TheFork. La Hublais comprend une photo de galette, une autre source de galette non confirmée et une photo de salle. RIV utilise trois photos de plats fournies par l’utilisateur, intégrées en Base64 sans réseau. La quatrième photo (salle) est également conservée dans assets/riv. Maria utilise une photo de pizza locale et deux photos de salle distantes avec sources alternatives. Aucun visuel d'un autre restaurant n'est substitué. Les téléchargements échoués conservent leurs liens en secours ; le navigateur masque les images qui ne chargent pas et centre une éventuelle photo unique sans la recadrer. Si aucune photo ne charge, une fiche de spécialités et un lien vers le restaurant s'affichent. Le build produit `dist/photos-report.json` pour vérifier combien de photos ont été intégrées par établissement. Il ne garantit pas la disponibilité des sources ni la résolution finale. Vérifier visuellement avant la présentation. Budgets et trajets indicatifs, réservations non confirmées.

Respecter les droits d'utilisation des photos avant publication, notamment sur un site public. Les liens source restent accessibles en cliquant sur les images.
