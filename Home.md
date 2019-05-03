

# Projet TLI

Page 29 à 40 du doc TLI 

## Fonctionnalités

- Page d'accueil avec
    - Menu
    - Formulaire d'identification
- Page d'information
- Page de consultation la liste des symptômes
- Page d'affichage de certaines pathologies en fonction de différents critères
- Page de recherche de pathologies par mot-clef
    - Identification nécéssaire
- Système gestion d'utilisateurs
    - Inscription
    - Log in
    - Suppression
    - Modification

## Contraintes techniques

- HTML5
- Norme d'accessibilité : AAA 
- 3 interactions
- Test sur Firefox
- LAMP
- Script SQL Fourni
- Responsive + CSS Impression
- MVC 
- Total validator
- PHP Documentor
- Utilisation de JQuery
- Ajax -> Concernant les filtres sur tableau
- WS en REST Json  

### Reflexion d'utilisation
- Moteur de template TWIG
- Moteur de routing maison
- Repository pour interroger la BD
- Framework PHP maison
- Framework CSS maison
- API + WS -> Ajax / JQuery

## BD

Utilisation de la BD fournie avec légère modification (ajout table utilisateur)
Création d'un système PDO pour interroger la base de données (repository)

-> Attention aux injections SQL 