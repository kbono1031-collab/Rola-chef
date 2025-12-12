# 🌮 Site Web Hola Chef - Restaurant Professionnel

## Description

Site web professionnel et moderne pour le restaurant **Hola Chef**, présentant un menu complet avec une interface élégante et responsive.

## Caractéristiques

### 🎨 Design
- **Palette de couleurs** : Jaune (#FFD700) et noir, reflétant l'identité visuelle du restaurant
- **Design responsive** : Optimisé pour tous les appareils (mobile, tablette, desktop)
- **Animations fluides** : Transitions et effets visuels modernes
- **Interface intuitive** : Navigation simple et claire

### 📋 Sections du Site

1. **Page d'accueil (Hero)**
   - Message de bienvenue accrocheur
   - Boutons d'action : "Voir le Menu" et "Commander Maintenant"
   - Mise en avant des points forts : Livraison Rapide, Fraîcheur Garantie, Qualité Premium

2. **Menu Principal**
   - **Wraps** : 9 variétés (avec badge "NEW" pour Merguez)
   - **Tacos** : 9 variétés incluant le spécial "Hola" (NEW)
   - **Burgers** : 4 variétés (Chicken, Viande Hachée, Double Chicken, Double V.Hachée)
   - **Plats** : 8 options
   - **Salades** : 9 variétés fraîches
   - **Panini** : 7 variétés
   - **Sandwich** : 7 variétés
   - **Sandwich Malibu** : 8 variétés premium
   - **Pasticcio** : 8 options
   - **Apéritifs** : Pops, Mixte, Nugget, Trio (par quantité)
   - **Suppléments** : 9 options de personnalisation
   - **Boissons** : Jus frais et boissons gazeuses

3. **Menu Petit Déjeuner**
   - Plat Halal spécial
   - Omelettes variées (5 options)
   - Pancakes (4 options)
   - Suppléments
   - Boissons chaudes et froides

4. **À Propos**
   - Présentation du restaurant
   - Valeurs et engagements
   - Points forts (ingrédients frais, préparation rapide, livraison, prix compétitifs)

5. **Contact**
   - Téléphone : **06 09 09 23 09**
   - Informations sur la livraison
   - Bouton d'appel direct
   - Horaires d'ouverture

6. **Footer**
   - Liens rapides de navigation
   - Informations de contact
   - Copyright

### ✨ Fonctionnalités Techniques

- **Navigation sticky** : Barre de navigation fixe qui suit le défilement
- **Menu hamburger** : Navigation mobile responsive
- **Onglets de catégories** : Changement de catégorie de menu fluide
- **Bouton "Retour en haut"** : Apparaît lors du défilement
- **Défilement fluide** : Animation smooth scroll pour tous les liens d'ancrage
- **Effet ripple** : Effet visuel sur les boutons au clic
- **Animations au scroll** : Les éléments apparaissent progressivement
- **Mise en évidence des nouveautés** : Badge "NEW" sur les nouveaux produits
- **Hover effects** : Effets au survol pour une meilleure interactivité

## Structure des Fichiers

```
hola-chef-website/
│
├── index.html          # Page principale du site
├── styles.css          # Feuille de styles CSS
├── script.js           # JavaScript pour l'interactivité
└── README.md           # Ce fichier
```

## Installation et Utilisation

### Option 1 : Ouvrir localement
1. Téléchargez tous les fichiers dans un dossier
2. Ouvrez `index.html` dans votre navigateur web

### Option 2 : Hébergement web
1. Uploadez tous les fichiers sur votre hébergeur web
2. Le site sera accessible via votre nom de domaine

### Hébergement recommandé
- **GitHub Pages** (gratuit)
- **Netlify** (gratuit)
- **Vercel** (gratuit)
- **Tout hébergeur web classique** (OVH, Hostinger, etc.)

## Personnalisation

### Modifier les couleurs
Dans `styles.css`, changez les variables CSS :
```css
:root {
    --primary-color: #FFD700;    /* Couleur principale */
    --secondary-color: #FFA500;   /* Couleur secondaire */
    --dark-color: #1a1a1a;       /* Couleur sombre */
}
```

### Ajouter des éléments au menu
Dans `index.html`, dupliquez une structure de menu-item et modifiez les informations :
```html
<div class="menu-item">
    <div class="item-header">
        <h4>Nom du plat</h4>
    </div>
    <div class="item-prices">
        <span class="price">Sans frites: <strong>XX DH</strong></span>
        <span class="price">Avec frites: <strong>XX DH</strong></span>
    </div>
</div>
```

### Modifier le numéro de téléphone
Remplacez tous les `06 09 09 23 09` et `tel:0609092309` par votre numéro.

## Technologies Utilisées

- **HTML5** : Structure sémantique
- **CSS3** : Styles modernes avec animations et transitions
- **JavaScript (Vanilla)** : Interactivité sans framework
- **Google Fonts** : Police Poppins
- **Font Awesome** : Icônes professionnelles

## Compatibilité

- ✅ Chrome / Edge (dernières versions)
- ✅ Firefox (dernières versions)
- ✅ Safari (dernières versions)
- ✅ Mobile Safari (iOS)
- ✅ Chrome Mobile (Android)

## Points Forts du Site

1. **Design professionnel** : Interface moderne et élégante
2. **Performance optimisée** : Chargement rapide
3. **SEO-friendly** : Structure HTML sémantique
4. **Accessible** : Navigation au clavier et lecteurs d'écran
5. **Multi-dispositif** : S'adapte à tous les écrans
6. **Facile à mettre à jour** : Code bien structuré et commenté

## Améliorations Futures Possibles

- 🛒 Système de commande en ligne
- 💳 Intégration de paiement
- 📍 Carte Google Maps interactive
- 🌐 Version multilingue (Arabe, Anglais)
- 📸 Galerie de photos des plats
- ⭐ Système d'avis clients
- 📱 Application mobile progressive (PWA)
- 🔔 Notifications push pour les promotions

## Support

Pour toute question ou assistance, contactez :
- 📞 Téléphone : 06 09 09 23 09

## Licence

© 2024 Hola Chef. Tous droits réservés.

---

**Créé avec passion pour servir les meilleurs plats ! 🌮🍔🌯**