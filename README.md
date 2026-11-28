# Site test – Alimentation & Sport

Site de test qui calcule la dépense énergétique d'une personne et lui recommande un programme sportif adapté.

## Site en ligne

https://sitetest-ten-zeta.vercel.app

## Fichiers du projet

| Fichier | Rôle |
| --- | --- |
| `index.html` | Toute l'interface du site (HTML, CSS et JavaScript) : formulaire, calcul de la dépense énergétique et affichage du programme recommandé. |
| `package.json` | Métadonnées du projet et configuration Node utilisée par Vercel pour le déploiement. |
| `api/programme.js` | Fonction serverless Vercel qui appelle l'API Anthropic pour générer le programme sportif. |

## Clé API

La clé `ANTHROPIC_API_KEY` est stockée dans les variables d'environnement de Vercel. Elle n'est jamais écrite dans le dépôt.
