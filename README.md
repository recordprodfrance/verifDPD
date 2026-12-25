# VerifDPE

Site statique en HTML, CSS et JavaScript, prévu pour GitHub Pages.

## Structure

- `index.html` : page d'accueil et simulateur
- `assets/style.css` : styles du site
- `assets/app.js` : calcul et affichage des résultats
- Pages d'information : mentions légales, confidentialité, cookies, conditions, partenariats et contact

## À compléter avant une exploitation commerciale

1. Remplacer les champs entre crochets dans les mentions légales et la page contact par les informations exactes de l'éditeur.
2. Vérifier l'adresse de contact et ajouter un moyen de contact fonctionnel.
3. Faire relire les informations réglementaires et juridiques avant toute campagne commerciale.
4. Ajouter les liens d'affiliation uniquement après acceptation des programmes partenaires et signaler clairement les liens rémunérés.
5. Ajouter le domaine personnalisé dans les paramètres GitHub Pages et créer les enregistrements DNS chez le registrar.

## Limites du simulateur

Le résultat est une estimation pédagogique et simplifiée. Il applique le rapport 1,7/1,9 à la consommation totale saisie lorsque le chauffage est électrique ou assuré par une pompe à chaleur, alors qu'en pratique seule la part d'électricité est concernée. Le résultat peut donc surestimer l'évolution, notamment pour un logement utilisant plusieurs énergies. Les seuils affichés sont les seuils standards d'un logement de plus de 40 m² situé sous 800 mètres d'altitude. Le classement officiel peut différer selon les données détaillées et les règles particulières applicables.


Le déploiement GitHub Pages est piloté par le workflow `.github/workflows/pages.yml` à chaque mise à jour de `main`.
