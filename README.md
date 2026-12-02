# TP HTML/CSS *Jujutsu Kaisen*

## Objectif
Réaliser sur VS Code une **carte de personnage inspirée de l’univers de Jujutsu Kaisen**, en utilisant **uniquement les balises HTML et propriétés CSS vues en cours**.  

Ce TP est à réaliser en **autonomie** pour valider les acquis vus ensemble lors des ateliers précédents. Vous devez reproduire au plus proche la maquette fournie.

<img src="resultat.png" alt="Gojo" width="100%"/>

---

# 1. Contenu à utiliser (textes + images + couleurs)

## ✔ Texte du personnage  
**Grade :** Exorciste de Classe Spéciale  
**Nom :** Satoru Gojo  

**Citation :**  
> « Ne t'en fais pas, je suis le plus fort. »

**Description :**  
> Professeur à l'école d'exorcisme de Tokyo et détenteur du légendaire Sixième Œil ainsi que du Sort de l'Infini.

**Sorts & Compétences :**
- Sort de l'Infini (Mukagen)  
- Équation Réversible : Rouge & Bleu  
- Territoire : Sphère de l'Espace Infini  

**Bouton :**  
*Déployer le territoire*  

---

## Images à utiliser
1. **`gojo_satoru.webp`** : la photo de profil du personnage.
2. **`satoru-gojo-wallpaper.jpg`** : l'image d'arrière-plan pour toute la page.

---

## Couleurs imposées

| Rôle | Teinte | Code Hexa |
| :--- | :--- | :--- |
| **Couleur principale (Infini / Sixième Œil)** | Cyan électrique | **#00d2ff** |
| **Couleur secondaire (Énergie Occulte)** | Violet spectral | **#a855f7** |
| **Fond de la carte** | Bleu nuit profond | **#121826** |
| **Fond des compétences** | Noir profond | **#090d16** |
| **Textes principaux** | Blanc / Gris bleuté | **#ffffff** / **#94a3b8** |

Vous devez utiliser au minimum ces couleurs dans votre feuille de style.

---

# 2. Balises HTML obligatoires

Les balises suivantes doivent apparaître dans votre fichier `index.html` :

- `div` (le conteneur principal de la carte)
- `span` (le badge du grade)
- `h1` (le nom de l’exorciste)
- `img` (l'image du personnage)
- `p` (pour la citation et la description)
- `ul` + `li` (la liste des compétences)
- `button` (le bouton d'action)

---

# 3. Propriétés CSS obligatoires

Vous devez mettre en pratique les propriétés fondamentales du CSS :

### Typographie & Texte
- `color` pour la couleur du texte
- `font-size` pour la taille de la police
- `font-style` pour la citation
- `font-weight` pour mettre en gras
- `text-transform` pour passer les textes en majuscules
- `text-align:` pour centrer le texte dans la carte et dans les `li`

### Boîtes, Marges & Mise en page
- `width` (ex: 480px pour la carte)
- `margin` pour centrer la carte horizontalement dans la page
- `padding` pour aérer l'intérieur de la carte, des boutons et des éléments de liste
- `border` pour la bordure extérieure de la carte et le contour de la photo
- `border-bottom` pour créer la ligne violette sous chaque compétence
- `border-radius` pour arrondir la carte, les compétences, et transformer l'image en cercle parfait (`50%`)

### Arrière-plan & Image de fond
- `background-image: url('satoru-gojo-wallpaper.jpg');` pour placer l'image sur le `body`
- `background-size: cover;` pour que l'image couvre tout l'écran
- `background-position: center;` pour centrer l'image
- `background-repeat: no-repeat;` pour éviter qu'elle ne se répète
- `background-attachment: fixed;` pour que le fond reste fixe

### Bonus Interactivité
- Utiliser la pseudo-classe `:hover` sur le bouton pour changer sa couleur au survol de la souris.

---

# 4. Contraintes de réalisation

1. Vous devez créer **deux fichiers** distincts et bien liés :
   - `index.html`
   - `style.css`

2. La carte doit :
   - être **parfaitement centrée** au milieu de l'écran
   - posséder une largeur fixe d'environ **480px**
   - avoir des **coins arrondis** et une **bordure cyan** nette

3. L'image de Satoru Gojo doit :
   - être ronde 
   - avoir un contour cyan 

4. La liste des compétences doit :
   - avoir ses puces masquées 
   - être **centrée**
   - avoir une **bordure violette uniquement en bas** 

5. Le fond de la page web doit utiliser l'image `satoru-gojo-wallpaper.jpg` en plein écran.

---

# 5. Maquette à reproduire

<img src="resultat.png" alt="Gojo" width="100%"/>

