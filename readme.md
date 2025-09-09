# Projet : Page Web Réactive avec Bootstrap

# Description
Ce projet consiste à créer une page Web réactive pour un restaurant fictif en utilisant Bootstrap et son système de grille. L'objectif est de structurer le contenu de manière claire et fluide en utilisant divers composants Bootstrap tels que la barre de navigation, les cartes, les formulaires et le système de grille.

# Technologies utilisées
- **HTML5** : Structure de base de la page.
- **Bootstrap 5** : Framework CSS utilisé pour la mise en page et la réactivité.
- **CSS** : Personnalisation des styles si nécessaire.
- **JavaScript (optionnel)** : Pour la gestion des interactions avancées.

---

## Explication des Concepts Clés
1. **Navbar (Barre de navigation)**
```html
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
```
- **navbar** : Classe de base pour définir une barre de navigation.
- **navbar-expand-lg** : Indique que la barre de navigation s'affichera en mode "hamburger" sur les écrans plus petits (moins de 992px) et s'étendra sur les écrans plus larges.
- **navbar-dark bg-dark** : Définit un thème sombre pour la barre de navigation.

# 2. **Classes de marges et espacements**
```html
<div class="container my-5">
```
- **my-5** : Ajoute une marge verticale (haut et bas) équivalente à `5` unités Bootstrap.

```html
<div class="mb-3">
```
- **mb-3** : Ajoute une marge en bas de `3` unités Bootstrap.

# 3. **Système de grille Bootstrap**
```html
<div class="row">
    <div class="col-md-6">
```
- **row** : Définit une ligne contenant des colonnes.
- **col-md-6** : Définit une colonne qui occupe 50% de l’espace sur les écrans moyens (>=768px).

# 4. **Boutons Bootstrap**
```html
<button type="submit" class="btn btn-primary">Envoyer</button>
```
- **btn** : Classe de base pour les boutons Bootstrap.
- **btn-primary** : Applique un style bleu principal au bouton.

# 5. **Cartes Bootstrap (Section Menu)**
```html
<div class="card">
    <img src="plat1.jpg" class="card-img-top" alt="Plat 1">
    <div class="card-body">
        <h5 class="card-title">Plat 1</h5>
        <p class="card-text">Description du plat 1.</p>
    </div>
</div>
```
- **card** : Conteneur de base pour les cartes Bootstrap.
- **card-img-top** : Image en haut de la carte.
- **card-body** : Conteneur interne contenant le titre et la description.

# 6. **Formulaire Bootstrap**
```html
<form>
    <div class="mb-3">
        <label for="name" class="form-label">Nom</label>
        <input type="text" class="form-control" id="name" required>
    </div>
</form>
```
- **form-label** : Style spécifique aux labels.
- **form-control** : Applique un style Bootstrap aux champs de formulaire.
- **required** : Rend le champ obligatoire.

# 7. **Section Héros avec Image de fond**
```html
<header class="hero bg-image text-white text-center py-5" style="background: url('hero.jpg') no-repeat center/cover; height: 400px;">
```
- **bg-image** : Classe personnalisée pour appliquer un arrière-plan d’image.
- **text-white** : Rend le texte blanc.
- **text-center** : Centre le texte horizontalement.
- **py-5** : Ajoute un padding vertical de `5` unités Bootstrap.

---

# Tests et Réactivité
- Tester la page sur différentes tailles d’écran pour s’assurer qu’elle s’adapte bien.
- Utiliser les outils de développement du navigateur (Inspecteur d’éléments) pour vérifier le comportement responsive.





