# 📐 Système de Géométrie 2D en C++


> Un système complet et robuste pour manipuler des points et des vecteurs en deux dimensions, développé en C++ avec compilation multi-fichiers.

---

## 📑 Table des Matières

1. [À Propos du Projet](#-à-propos-du-projet)
2. [Fonctionnalités](#-fonctionnalités)
3. [Prérequis](#-prérequis)
4. [Installation](#-installation)
5. [Structure du Projet](#-structure-du-projet)
6. [Compilation](#-compilation)
7. [Utilisation](#-utilisation)
8. [Documentation API](#-documentation-api)
9. [Exemples](#-exemples)
10. [Explications Détaillées](#-explications-détaillées)
11. [Concepts Clés](#-concepts-clés)
12. [Résolution de Problèmes](#-résolution-de-problèmes)
13. [Contribuer](#-contribuer)
14. [Licence](#-licence)

---

## 🎯 À Propos du Projet

Ce projet implémente une *bibliothèque de géométrie 2D* en C++ moderne, permettant de manipuler des points et des vecteurs dans un plan cartésien.

### Objectifs Pédagogiques

- ✅ Comprendre les *structures* (struct) en C++
- ✅ Maîtriser la *compilation multi-fichiers* (.h / .cpp)
- ✅ Apprendre le *passage de paramètres* (valeur, référence, pointeur)
- ✅ Utiliser la *surcharge de fonctions*
- ✅ Appliquer les *templates* pour créer du code générique
- ✅ Adopter les *bonnes pratiques* de développement C++

### Cas d'Usage Réels

Ce type de système est la fondation de :
- 🎮 *Moteurs de jeux vidéo* (Unity, Unreal Engine)
- 🖼 *Logiciels graphiques* (Photoshop, Illustrator)
- 🤖 *Simulations physiques* (robotique, mécanique)
- 📊 *Visualisation de données* (graphiques, diagrammes)

---

## ✨ Fonctionnalités

### Points 2D (Point2f)

| Fonctionnalité | Description | Exemple |
|----------------|-------------|---------|
| *Création* | Instancier un point avec coordonnées | MakeP2f(5.0f, 10.0f) |
| *Translation* | Déplacer un point dans le plan | Translate(p, 3.0f, 4.0f) |
| *Mise à l'échelle* | Agrandir/réduire les coordonnées | Scale(p, 2.0f, 2.0f) |
| *Rotation* | Faire pivoter autour de l'origine | Rotate(p, 90.0f) |
| *Affichage* | Convertir en chaîne lisible | ToString(p) |

### Vecteurs 2D (Vector2f)

| Fonctionnalité | Description | Exemple |
|----------------|-------------|---------|
| *Création* | Vecteur depuis coordonnées ou 2 points | MakeV2f(1.0f, 2.0f) |
| *Addition* | Somme de deux vecteurs | Add(v1, v2) |
| *Soustraction* | Différence de deux vecteurs | Sub(v1, v2) |
| *Multiplication scalaire* | Multiplier par un nombre | Scale(v, 2.5f) |
| *Produit scalaire* | Calculer le dot product | Dot(v1, v2) |
| *Longueur* | Magnitude du vecteur | Length(v) |
| *Normalisation* | Vecteur unitaire (longueur = 1) | Normalize(v) |
| *Interpolation* | LERP entre deux vecteurs | Lerp(v1, v2, 0.5f) |
| *Déterminant* | Cross product en 2D | Determinant(v1, v2) |

### Utilitaires

- 📝 *ToString* : Convertit n'importe quel type en chaîne de caractères
- 🖨 *Print* : Affiche plusieurs valeurs avec formatage automatique
- 🔄 Support de std::vector et st

## 📥 Installation

### Étape 1 : Cloner ou Télécharger le Projet

bash
# Via Git (si disponible)
git clone https://github.com/votre-repo/geometry2d.git
cd geometry2d

# OU créer manuellement la structure de dossiers
mkdir geometry2d
cd geometry2d


### Étape 2 : Créer la Structure de Fichiers


geometry2d/
├── main.cpp          # Programme principal de test
├── point.h           # Déclarations de Point2f
├── point.cpp         # Implémentations de Point2f
├── vector.h          # Déclarations de Vector2f
├── vector.cpp        # Implémentations de Vector2f
└── utils.h           # Fonctions utilitaires (ToString, Print)


### Étape 3 : Copier les Fichiers

Copiez le contenu de chaque fichier fourni dans les artifacts ci-dessus.

---

## 🏗 Structure du Projet

### Organisation des Fichiers

plaintext
📦 geometry2d/
│
├── 📄 main.cpp              ← Point d'entrée du programme
│   └── Contient les tests de toutes les fonctionnalités
│
├── 📄 point.h               ← Interface publique de Point2f
│   ├── Déclaration de la structure Point2f
│   └── Prototypes des fonctions de manipulation
│
├── 📄 point.cpp             ← Implémentation des fonctions Point2f
│   └── Code source complet des opérations sur les points
│
├── 📄 vector.h              ← Interface publique de Vector2f
│   ├── Déclaration de la structure Vector2f
│   └── Prototypes des fonctions de manipulation
│
├── 📄 vector.cpp            ← Implémentation des fonctions Vector2f
│   └── Code source complet des opérations sur les vecteurs
│
└── 📄 utils.h               ← Utilitaires génériques (header-only)
    ├── Templates ToString (conversion en texte)
    └── Template Print (affichage formaté)
---

## ⚙ Compilation

### Méthode 1 : Ligne de Commande Simple

bash
# Compilation de tous les fichiers en une seule commande
g++ main.cpp point.cpp vector.cpp -o geometry

# Exécution du programme
./geometry          # Linux/macOS
geometry.exe        # Windows


### Méthode 2 : Compilation Étape par Étape

bash
# Étape 1 : Compiler chaque fichier en objet (.o)
g++ -c point.cpp -o point.o
g++ -c vector.cpp -o vector.o
g++ -c main.cpp -o main.o

# Étape 2 : Lier tous les objets
g++ point.o vector.o main.o -o geometry

# Étape 3 : Exécuter
./geometry


### Méthode 3 : Makefile (Automatisation)

Créez un fichier Makefile :

makefile
# Compilateur et options
CXX = g++
CXXFLAGS = -std=c++17 -Wall -Wextra

# Fichiers
TARGET = geometry
SOURCES = main.cpp point.cpp vector.cpp
OBJECTS = $(SOURCES:.cpp=.o)

# Règle par défaut
all: $(TARGET)

# Compilation du programme final
$(TARGET): $(OBJECTS)
	$(CXX) $(CXXFLAGS) -o $@ $^

# Compilation des fichiers objets
%.o: %.cpp
	$(CXX) $(CXXFLAGS) -c $< -o $@

# Nettoyage
clean:
	rm -f $(OBJECTS) $(TARGET)

# Exécution
run: $(TARGET)
	./$(TARGET)

.PHONY: all clean run


*Utilisation* :
bash
make              # Compile le projet
make run          # Compile et exécute
make clean        # Supprime les fichiers générés


### Méthode 4 : VS Code avec tasks.json

Créez .vscode/tasks.json :

json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Compiler C++ Geometry",
            "type": "shell",
            "command": "g++",
            "args": [
                "-std=c++17",
                "-Wall",
                "main.cpp",
                "point.cpp",
                "vector.cpp",
                "-o",
                "geometry"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "problemMatcher": ["$gcc"],
            "detail": "Compilation du projet geometry2d"
        }
    ]
}


*Raccourci* : Ctrl + Shift + B (Windows/Linux) ou Cmd + Shift + B (macOS)

---

## 🚀 Utilisation

### Exemple Basique

cpp
#include "point.h"
#include "vector.h"
#include "utils.h"

int main() {
    // Créer un point
    Point2f p = MakeP2f(10.0f, 20.0f);
    Print("Point créé:", ToString(p));
    
    // Déplacer le point
    Point2f p2 = Translate(p, 5.0f, -3.0f);
    Print("Point déplacé:", ToString(p2));
    
    // Créer un vecteur
    Vector2f v = MakeV2f(1.0f, 1.0f);
    Vector2f vNorm = Normalize(v);
    Print("Vecteur normalisé:", ToString(vNorm));
    
    return 0;
}


*Sortie attendue* :

Point créé: Point2f(10, 20)
Point déplacé: Point2f(15, 17)
Vecteur normalisé: Vector2f(0.707107, 0.707107)


---

## 📚 Documentation API

### Point2f

#### Structure

cpp
struct Point2f {
    float x;  // Coordonnée horizontale
    float y;  // Coordonnée verticale
};


#### Fonctions

##### MakeP2f
cpp
Point2f MakeP2f(float x, float y);

*Description* : Crée un point aux coordonnées spécifiées.

*Paramètres* :
- x : Position sur l'axe horizontal
- y : Position sur l'axe vertical

*Retour* : Un nouveau point Point2f

*Exemple* :
cpp
Point2f origine = MakeP2f(0.0f, 0.0f);
Point2f p = MakeP2f(5.0f, 10.0f);


---

##### Translate (surcharge 1)
cpp
Point2f Translate(const Point2f& p, float dx, float dy);

*Description* : Déplace un point de dx unités horizontalement et dy verticalement.

*Paramètres* :
- p : Point de départ (par référence constante)
- dx : Déplacement horizontal
- dy : Déplacement vertical

*Retour* : Nouveau point déplacé

*Exemple* :
cpp
Point2f p1 = MakeP2f(2.0f, 3.0f);
Point2f p2 = Translate(p1, 10.0f, 5.0f);  // Résultat: (12, 8)


---

##### Translate (surcharge 2)
cpp
Point2f Translate(const Point2f& p, const Vector2f& v);

*Description* : Déplace un point selon un vecteur de déplacement.

*Paramètres* :
- p : Point de départ
- v : Vecteur de déplacement

*Retour* : Nouveau point déplacé

*Exemple* :
cpp
Point2f p = MakeP2f(5.0f, 5.0f);
Vector2f deplacement = MakeV2f(3.0f, -2.0f);
Point2f resultat = Translate(p, deplacement);  // Résultat: (8, 3)


---

##### Scale (surcharge 1)
cpp
Point2f Scale(const Point2f& p, float sx, float sy);

*Description* : Met à l'échelle un point (multiplie ses coordonnées).

*Paramètres* :
- p : Point de départ
- sx : Facteur d'échelle horizontal
- sy : Facteur d'échelle vertical

*Retour* : Point mis à l'échelle

*Exemple* :
cpp
Point2f p = MakeP2f(3.0f, 4.0f);
Point2f double_p = Scale(p, 2.0f, 2.0f);  // Résultat: (6, 8)


---

##### Scale (surcharge 2)
cpp
Point2f Scale(const Point2f& p, const Vector2f& s);

*Description* : Met à l'échelle un point selon un vecteur.

*Paramètres* :
- p : Point de départ
- s : Vecteur contenant les facteurs d'échelle

*Retour* : Point mis à l'échelle

---

##### Rotate
cpp
Point2f Rotate(const Point2f& p, float angleDegree);

*Description* : Fait pivoter un point autour de l'origine (0, 0).

*Paramètres* :
- p : Point à faire pivoter
- angleDegree : Angle de rotation en degrés (sens anti-horaire)

*Retour* : Point après rotation

*Formule mathématique* :

x' = x × cos(θ) - y × sin(θ)
y' = x × sin(θ) + y × cos(θ)


*Exemple* :
cpp
Point2f p = MakeP2f(1.0f, 0.0f);
Point2f p90 = Rotate(p, 90.0f);  // Résultat: ≈(0, 1)
Point2f p180 = Rotate(p, 180.0f); // Résultat: ≈(-1, 0)


---

##### ToString
cpp
std::string ToString(const Point2f& p);

*Description* : Convertit un point en chaîne de caractères lisible.

*Retour* : Chaîne au format "Point2f(x, y)"

*Exemple* :
cpp
Point2f p = MakeP2f(3.5f, 7.2f);
std::string s = ToString(p);  // "Point2f(3.5, 7.2)"


---

### Vector2f

#### Structure

cpp
struct Vector2f {
    float x;  // Composante horizontale
    float y;  // Composante verticale
};


#### Fonctions

##### MakeV2f (surcharge 1)
cpp
Vector2f MakeV2f(float x, float y);

*Description* : Crée un vecteur à partir de composantes.

*Exemple* :
cpp
Vector2f v = MakeV2f(3.0f, 4.0f);  // Vecteur de longueur 5


---

##### MakeV2f (surcharge 2)
cpp
Vector2f MakeV2f(const Point2f& a, const Point2f& b);

*Description* : Crée un vecteur allant du point a vers le point b.

*Formule* : v = b - a

*Exemple* :
cpp
Point2f p1 = MakeP2f(1.0f, 2.0f);
Point2f p2 = MakeP2f(4.0f, 6.0f);
Vector2f v = MakeV2f(p1, p2);  // Résultat: (3, 4)


---

##### Add
cpp
Vector2f Add(const Vector2f& a, const Vector2f& b);

*Description* : Additionne deux vecteurs composante par composante.

*Formule* : (a.x + b.x, a.y + b.y)

*Exemple* :
cpp
Vector2f v1 = MakeV2f(1.0f, 2.0f);
Vector2f v2 = MakeV2f(3.0f, 4.0f);
Vector2f somme = Add(v1, v2);  // Résultat: (4, 6)


---

##### Sub
cpp
Vector2f Sub(const Vector2f& a, const Vector2f& b);

*Description* : Soustrait le vecteur b du vecteur a.

*Formule* : (a.x - b.x, a.y - b.y)

*Exemple* :
cpp
Vector2f v1 = MakeV2f(5.0f, 8.0f);
Vector2f v2 = MakeV2f(2.0f, 3.0f);
Vector2f diff = Sub(v1, v2);  // Résultat: (3, 5)


---

##### Scale
cpp
Vector2f Scale(const Vector2f& v, float scalar);

*Description* : Multiplie un vecteur par un nombre (scalaire).

*Formule* : (v.x × scalar, v.y × scalar)

*Exemple* :
cpp
Vector2f v = MakeV2f(2.0f, 3.0f);
Vector2f triple = Scale(v, 3.0f);  // Résultat: (6, 9)


---

##### Dot
cpp
float Dot(const Vector2f& a, const Vector2f& b);

*Description* : Calcule le produit scalaire (dot product) de deux vecteurs.

*Formule* : a.x × b.x + a.y × b.y

*Interprétation* :
- > 0 : Vecteurs dans la même direction générale
- = 0 : Vecteurs perpendiculaires (angle de 90°)
- < 0 : Vecteurs dans des directions opposées

*Exemple* :
cpp
Vector2f v1 = MakeV2f(1.0f, 0.0f);
Vector2f v2 = MakeV2f(0.0f, 1.0f);
float dot = Dot(v1, v2);  // Résultat: 0 (perpendiculaires)


---

##### Length
cpp
float Length(const Vector2f& v);

*Description* : Calcule la longueur (magnitude/norme) d'un vecteur.

*Formule* : √(x² + y²) (théorème de Pythagore)

*Exemple* :
cpp
Vector2f v = MakeV2f(3.0f, 4.0f);
float longueur = Length(v);  // Résultat: 5.0


---

##### Normalize
cpp
Vector2f Normalize(const Vector2f& v);

*Description* : Convertit un vecteur en vecteur unitaire (longueur = 1) tout en conservant sa direction.

*Formule* : v / ||v|| où ||v|| est la longueur

*Cas particulier* : Retourne (0, 0) si le vecteur d'entrée est nul.

*Exemple* :
cpp
Vector2f v = MakeV2f(3.0f, 4.0f);  // Longueur = 5
Vector2f vNorm = Normalize(v);     // Résultat: (0.6, 0.8)
float len = Length(vNorm);         // Résultat: 1.0


---

##### Lerp
cpp
Vector2f Lerp(const Vector2f& a, const Vector2f& b, float t);

*Description* : Interpolation linéaire entre deux vecteurs.

*Paramètres* :
- a : Vecteur de départ
- b : Vecteur d'arrivée
- t : Facteur d'interpolation (0.0 à 1.0)

*Formule* : a + (b - a) × t

**Résultats selon t** :
- t = 0.0 → Retourne a
- t = 0.5 → Retourne le milieu entre a et b
- t = 1.0 → Retourne b

*Exemple* :
cpp
Vector2f v1 = MakeV2f(0.0f, 0.0f);
Vector2f v2 = MakeV2f(10.0f, 10.0f);
Vector2f milieu = Lerp(v1, v2, 0.5f);  // Résultat: (5, 5)
Vector2f trois_quarts = Lerp(v1, v2, 0.75f);  // Résultat: (7.5, 7.5)


*Usage* : Animations fluides, transitions progressives.

---

##### Determinant
cpp
float Determinant(const Vector2f& a, const Vector2f& b);

*Description* : Calcule le déterminant (cross product en 2D) de deux vecteurs.

*Formule* : a.x × b.y - a.y × b.x

*Interprétation* :
- > 0 : b est à *gauche* de a (rotation anti-horaire)
- = 0 : Vecteurs *colinéaires* (parallèles)
- < 0 : b est à *droite* de a (rotation horaire)

*Valeur absolue* : Aire du parallélogramme formé par les deux vecteurs.

*Exemple* :
cpp
Vector2f v1 = MakeV2f(1.0f, 0.0f);
Vector2f v2 = MakeV2f(0.0f, 1.0f);
float det = Determinant(v1, v2);  // Résultat: 1.0 (v2 à gauche de v1)


---

##### ToString
cpp
std::string ToString(const Vector2f& v);

*Description* : Convertit un vecteur en chaîne de caractères.

*Retour* : Format "Vector2f(x, y)"

---

### Utilitaires (utils.h)

#### ToString (template générique)
cpp
template<typename T>
std::string ToString(const T& value);

*Description* : Convertit n'importe quel type supportant l'opérateur << en chaîne.

*Support* :
- Types primitifs : int, float, double, bool, char
- Types standard : std::string
- Types personnalisés : Point2f, Vector2f
- Conteneurs : std::vector<T>, std::map<K, V>

---

#### Print (template variadique)
cpp
template<typename T, typename... Args>
void Print(const T& first, const Args&... args);

*Description* : Affiche plusieurs valeurs séparées par des virgules, suivies d'un retour à la ligne.

*Exemple* :
cpp
Point2f p = MakeP2f(1.0f, 2.0f);
Vector2f v = MakeV2f(3.0f, 4.0f);
Print("Point:", ToString(p), "Vecteur:", ToString(v));
// Sortie: Point:, Point2f(1, 2), Vecteur:, Vector2f(3, 4)


---

## 💡 Exemples

### Exemple 1 : Manipulation de Points

cpp
#include "point.h"
#include "utils.h"

int main() {
    // Créer un point initial
    Point2f centre = MakeP2f(0.0f, 0.0f);
    Print("Centre:", ToString(centre));
    
    // Déplacer le point
    Point2f nouveau = Translate(centre, 10.0f, 5.0f);
    Print("Après translation:", ToString(nouveau));
    
    // Agrandir le point (par rapport à l'origine)
    Point2f agrandi = Scale(nouveau, 2.0f, 2.0f);
    Print("Après mise à l'échelle:", ToString(agrandi));
    
    // Rotation de 45 degrés
    Point2f tourne = Rotate(agrandi, 45.0f);
    Print("Après rotation:", ToString(tourne));
    
    return 0;
}


*Sortie* :

Centre: Point2f(0, 0)
Après translation: Point2f(10, 5)
Après mise à l'échelle: Point2f(20, 10)
Après rotation: Point2f(7.07107, 21.2132)


---

### Exemple 2 : Calculs de Vecteurs

cpp
#include "vector.h"
#include "utils.h"

int main() {
    // Créer deux vecteurs
    Vector2f force1 = MakeV2f(3.0f, 4.0f);
    Vector2f force2 = MakeV2f(1.0f, 2.0f);
    
    // Force résultante
    Vector2f resultante = Add(force1, force2);
    Print("Force résultante:", ToString(resultante));
    
    // Intensité de la force
    float intensite = Length(resultante);
    Print("Intensité:", intensite);
    
    // Direction normalisée
    Vector2f direction = Normalize(resultante);
    Print("Direction unitaire:", ToString(direction));
    
    // Vérifier la perpendicularité
    float produit = Dot(force1, force2);
    Print("Produit scalaire:", produit);
    if (produit == 0) {
        Print("Les forces sont perpendiculaires");
    }
    
    return 0;
}


---

### Exemple 3 : Trajectoire avec Interpolation

cpp
#include "point.h"
#include "vector.h"
#include "utils.h"

int main() {
    // Positions de départ et d'arrivée
    Point2f depart = MakeP2f(0.0f, 0.0f);
    Point2f arrivee = MakeP2f(100.0f, 50.0f);
    
    // Vecteur de déplacement
    Vector2f deplacement = MakeV2f(depart, arrivee);
    
    Print("=== Simulation de trajectoire ===");
    Print("Départ:", ToString(depart));
    Print("Arrivée:", ToString(arrivee));
    
    // Animation en 5 étapes
    for (int i = 0; i <= 5; ++i) {
        float t = i / 5.0f;  // De 0.0 à 1.0
        
        // Interpoler le vecteur
        Vector2f vecteurActuel = Scale(deplacement, t);
        
        // Calculer la position actuelle
        Point2f positionActuelle = Translate(depart, vecteurActuel);
        
        Print("Étape", i, "- t =", t, "→", ToString(positionActuelle));
    }
    
    return 0;
}


*Sortie* :

=== Simulation de trajectoire ===
Départ: Point2f(0, 0)
Arrivée: Point2f(100, 50)
Étape 0 - t = 0 → Point2f(0, 0)
Étape 1 - t = 0.2 → Point2f(20, 10)
Étape 2 - t = 0.4 → Point2f(40, 20)
Étape 3 - t = 0.6 → Point2f(60, 30)
Étape 4 - t = 0.8 → Point2f(80, 40)
Étape 5 - t = 1 → Point2f(100, 50)


---

### Exemple 4 : Détection de Collision (Cercles)

cpp
#include "point.h"
#include "vector.h"
#include "utils.h"

// Fonction pour vérifier si deux cercles se touchent
bool CirclesCollide(Point2f center1, float radius1, Point2f center2, float radius2) {
    // Vecteur entre les deux centres
    Vector2f distance = MakeV2f(center1, center2);
    float distanceLength = Length(distance);
    
    // Les cercles se touchent si la distance est inférieure à la somme des rayons
    return distanceLength <= (radius1 + radius2);
}

int main() {
    // Cercle 1 : centre (0, 0), rayon 5
    Point2f c1 = MakeP2f(0.0f, 0.0f);
    float r1 = 5.0f;
    
    // Cercle 2 : centre (8, 0), rayon 4
    Point2f c2 = MakeP2f(8.0f, 0.0f);
    float r2 = 4.0f;
    
    Print("Cercle 1:", ToString(c1), "rayon =", r1);
    Print("Cercle 2:", ToString(c2), "rayon =", r2);
    
    if (CirclesCollide(c1, r1, c2, r2)) {
        Print("✅ Les cercles se touchent !");
    } else {
        Print("❌ Les cercles ne se touchent pas.");
    }
    
    // Calculer la distance entre les centres
    Vector2f vec = MakeV2f(c1, c2);
    float dist = Length(vec);
    Print("Distance entre centres:", dist);
    Print("Somme des rayons:", r1 + r2);
    
    return 0;
}


*Sortie* :

Cercle 1: Point2f(0, 0) rayon = 5
Cercle 2: Point2f(8, 0) rayon = 4
✅ Les cercles se touchent !
Distance entre centres: 8
Somme des rayons: 9


---

### Exemple 5 : Réflexion d'un Vecteur (Rebond)

cpp
#include "vector.h"
#include "utils.h"

// Fonction pour calculer la réflexion d'un vecteur par rapport à une normale
Vector2f Reflect(const Vector2f& incident, const Vector2f& normal) {
    // Formule : R = I - 2 * (I · N) * N
    float dotProduct = Dot(incident, normal);
    Vector2f scaledNormal = Scale(normal, 2.0f * dotProduct);
    return Sub(incident, scaledNormal);
}

int main() {
    // Vecteur incident (balle qui arrive)
    Vector2f incident = MakeV2f(1.0f, -1.0f);
    Print("Vecteur incident:", ToString(incident));
    
    // Normale de la surface (mur horizontal)
    Vector2f normal = MakeV2f(0.0f, 1.0f);
    Print("Normale:", ToString(normal));
    
    // Calculer la réflexion
    Vector2f reflechi = Reflect(incident, normal);
    Print("Vecteur réfléchi:", ToString(reflechi));
    
    // Vérifier que la réflexion est correcte
    Print("\n--- Vérification ---");
    Print("Angle avec normale avant:", Dot(incident, normal));
    Print("Angle avec normale après:", Dot(reflechi, normal));
    
    return 0;
}


*Sortie* :

Vecteur incident: Vector2f(1, -1)
Normale: Vector2f(0, 1)
Vecteur réfléchi: Vector2f(1, 1)

--- Vérification ---
Angle avec normale avant: -1
Angle avec normale après: 1


---

### Exemple 6 : Calcul d'Angle entre Vecteurs

cpp
#include "vector.h"
#include "utils.h"
#include <cmath>

// Fonction pour calculer l'angle en degrés entre deux vecteurs
float AngleBetween(const Vector2f& a, const Vector2f& b) {
    // Formule : cos(θ) = (a · b) / (||a|| × ||b||)
    float dot = Dot(a, b);
    float lengthA = Length(a);
    float lengthB = Length(b);
    
    float cosTheta = dot / (lengthA * lengthB);
    float angleRad = std::acos(cosTheta);
    float angleDeg = angleRad * 180.0f / 3.14159265f;
    
    return angleDeg;
}

int main() {
    // Vecteurs à tester
    Vector2f v1 = MakeV2f(1.0f, 0.0f);  // Vers la droite
    Vector2f v2 = MakeV2f(0.0f, 1.0f);  // Vers le haut
    Vector2f v3 = MakeV2f(-1.0f, 0.0f); // Vers la gauche
    Vector2f v4 = MakeV2f(1.0f, 1.0f);  // Diagonale
    
    Print("v1:", ToString(v1));
    Print("v2:", ToString(v2));
    Print("v3:", ToString(v3));
    Print("v4:", ToString(v4));
    Print("");
    
    Print("Angle entre v1 et v2:", AngleBetween(v1, v2), "degrés");
    Print("Angle entre v1 et v3:", AngleBetween(v1, v3), "degrés");
    Print("Angle entre v1 et v4:", AngleBetween(v1, v4), "degrés");
    
    return 0;
}


*Sortie* :

v1: Vector2f(1, 0)
v2: Vector2f(0, 1)
v3: Vector2f(-1, 0)
v4: Vector2f(1, 1)

Angle entre v1 et v2: 90 degrés
Angle entre v1 et v3: 180 degrés
Angle entre v1 et v4: 45 degrés


---

## 🧠 Explications Détaillées

### 1. Structures en C++ vs C

#### En Langage C

c
struct Point2f {
    float x;
    float y;
};

// OBLIGATOIRE : utiliser "struct" à chaque fois
struct Point2f p;
p.x = 10.0f;
p.y = 20.0f;


*Limitations* :
- ❌ Répétition du mot-clé struct
- ❌ Pas de fonctions membres
- ❌ Pas de surcharge de fonctions
- ❌ Pas de références

#### En Langage C++

cpp
struct Point2f {
    float x;
    float y;
};

// "struct" est OPTIONNEL
Point2f p;
p.x = 10.0f;
p.y = 20.0f;


*Avantages* :
- ✅ Syntaxe plus simple
- ✅ Support des références (&)
- ✅ Surcharge de fonctions
- ✅ Templates
- ✅ Const-correctness

---

### 2. Passage de Paramètres : Guide Complet

#### a) Par Valeur (Copie)

cpp
void ProcessPoint(Point2f p) {
    p.x += 10;  // Modifie la COPIE uniquement
}

Point2f original = MakeP2f(5, 5);
ProcessPoint(original);
Print(ToString(original));  // Toujours (5, 5)


*Avantages* :
- ✅ Sécurité : l'original n'est jamais modifié
- ✅ Simplicité : pas de syntaxe spéciale

*Inconvénients* :
- ❌ Coûteux en mémoire (copie complète)
- ❌ Lent pour de grandes structures

*Quand l'utiliser* : Pour les petits types (int, float, char)

---

#### b) Par Pointeur

cpp
void ProcessPoint(Point2f* p) {
    p->x += 10;  // Modifie l'ORIGINAL
}

Point2f original = MakeP2f(5, 5);
ProcessPoint(&original);  // Passer l'adresse avec &
Print(ToString(original));  // Maintenant (15, 5)


*Avantages* :
- ✅ Pas de copie
- ✅ Peut modifier l'original

*Inconvénients* :
- ❌ Syntaxe lourde (-> et &)
- ❌ Possibilité de pointeur NULL
- ❌ Moins sûr

*Quand l'utiliser* : Code C hérité, allocation dynamique

---

#### c) Par Référence (Recommandé en C++)

cpp
void ProcessPoint(Point2f& p) {
    p.x += 10;  // Modifie l'ORIGINAL, syntaxe simple
}

Point2f original = MakeP2f(5, 5);
ProcessPoint(original);  // Pas besoin de &
Print(ToString(original));  // Maintenant (15, 5)


*Avantages* :
- ✅ Pas de copie
- ✅ Syntaxe simple (comme par valeur)
- ✅ Pas de risque de NULL

*Inconvénients* :
- ❌ Peut modifier l'original (mais c'est voulu)

*Quand l'utiliser* : *TOUJOURS en C++ pour les structures*

---

#### d) Par Référence Constante (Meilleure Pratique)

cpp
void DisplayPoint(const Point2f& p) {
    Print(ToString(p));
    // p.x = 100;  // ERREUR de compilation !
}

Point2f original = MakeP2f(5, 5);
DisplayPoint(original);  // Sûr et efficace


*Avantages* :
- ✅ Pas de copie (rapide)
- ✅ Protection contre la modification
- ✅ Syntaxe simple
- ✅ Intention claire

*Quand l'utiliser* : *Lectures de structures (la plupart du temps)*

---

### Tableau Récapitulatif

| Type | Syntaxe | Copie ? | Modifiable ? | Performance | Usage |
|------|---------|---------|--------------|-------------|-------|
| *Valeur* | Point2f p | ✅ Oui | Local uniquement | ❌ Lent | Petits types |
| *Pointeur* | Point2f* p | ❌ Non | ✅ Oui | ✅ Rapide | Code C legacy |
| *Référence* | Point2f& p | ❌ Non | ✅ Oui | ✅ Rapide | Modifications |
| *Ref. const* | const Point2f& p | ❌ Non | ❌ Non | ✅ Rapide | *Lectures* |

---

### 3. Surcharge de Fonctions

En C++, plusieurs fonctions peuvent avoir *le même nom* si leurs paramètres diffèrent.

cpp
// Surcharge de Translate
Point2f Translate(const Point2f& p, float dx, float dy);
Point2f Translate(const Point2f& p, const Vector2f& v);

// Le compilateur choisit automatiquement :
Point2f p1 = Translate(p, 5.0f, 10.0f);     // Utilise version 1
Point2f p2 = Translate(p, vecteur);         // Utilise version 2


*Règles de surcharge* :
- ✅ Nombre de paramètres différent
- ✅ Types de paramètres différents
- ✅ Ordre des paramètres différent
- ❌ Type de retour seul ne suffit PAS

*Exemple invalide* :
cpp
int Calculate(float x);
float Calculate(float x);  // ERREUR : même signature


---

### 4. Templates : Programmation Générique

Les templates permettent d'écrire du code qui fonctionne avec *n'importe quel type*.

#### ToString générique

cpp
template<typename T>
std::string ToString(const T& value) {
    std::ostringstream oss;
    oss << value;
    return oss.str();
}

// Fonctionne avec :
ToString(42);              // int
ToString(3.14f);           // float
ToString("Hello");         // const char*
ToString(monPoint);        // Point2f (si ToString existe)


*Avantages* :
- ✅ Code réutilisable
- ✅ Type-safe (vérifié à la compilation)
- ✅ Pas de perte de performance

#### Spécialisation de Template

Pour les conteneurs complexes :

cpp
// Version générale
template<typename T>
std::string ToString(const T& value);

// Spécialisation pour std::vector
template<typename T>
std::string ToString(const std::vector<T>& vec) {
    std::ostringstream oss;
    oss << "[";
    for (size_t i = 0; i < vec.size(); ++i) {
        oss << ToString(vec[i]);  // Appel récursif
        if (i + 1 < vec.size()) oss << ", ";
    }
    oss << "]";
    return oss.str();
}


*Utilisation* :
cpp
std::vector<int> nombres = {1, 2, 3, 4, 5};
Print(ToString(nombres));  // Sortie: [1, 2, 3, 4, 5]

std::vector<Point2f> points = {MakeP2f(0,0), MakeP2f(1,1)};
Print(ToString(points));  // Sortie: [Point2f(0, 0), Point2f(1, 1)]


---

### 5. Principe du "Make"

Convention de nommage pour les fonctions de création :

cpp
// ✅ BON : Clair et cohérent
Point2f MakeP2f(float x, float y);
Vector2f MakeV2f(float x, float y);
Rectangle MakeRect(float w, float h);

// ❌ ÉVITER : Incohérent
Point2f CreatePoint(float x, float y);
Vector2f NewVector(float x, float y);
Rectangle InitRectangle(float w, float h);


*Avantages* :
- ✅ Cohérence dans tout le code
- ✅ Facile à trouver avec l'autocomplétion (Make + TAB)
- ✅ Intention claire (création d'objet)

---

### 6. Mathématiques des Vecteurs

#### Produit Scalaire (Dot Product)

*Formule* : a · b = ||a|| × ||b|| × cos(θ)

*Applications* :
1. *Tester la perpendicularité* :
   cpp
   if (Dot(v1, v2) == 0) {
       Print("Vecteurs perpendiculaires !");
   }
   

2. *Calculer la projection* :
   cpp
   float projection = Dot(v, axis) / Length(axis);
   

3. *Tester la direction* :
   cpp
   float dot = Dot(deplacement, direction);
   if (dot > 0) {
       Print("Même direction");
   } else {
       Print("Direction opposée");
   }
   

---

#### Déterminant (Cross Product 2D)

*Formule* : det(a, b) = a.x × b.y - a.y × b.x

*Applications* :
1. *Tester l'orientation* :
   cpp
   float det = Determinant(AB, AC);
   if (det > 0) {
       Print("C est à GAUCHE de AB");
   } else if (det < 0) {
       Print("C est à DROITE de AB");
   } else {
       Print("A, B, C sont alignés");
   }
   

2. *Calculer une aire* :
   cpp
   float aire = std::abs(Determinant(v1, v2)) / 2.0f;
   

---

#### Normalisation

*But* : Obtenir un vecteur de *longueur 1* (vecteur unitaire).

*Utilité* :
- Représenter une direction pure
- Déplacements à vitesse constante
- Calculs d'éclairage (normales de surface)

*Exemple de jeu vidéo* :
cpp
// Joueur appuie sur les touches
Vector2f input = MakeV2f(joystickX, joystickY);

// Normaliser pour vitesse constante
Vector2f direction = Normalize(input);

// Déplacement à vitesse fixe
float speed = 5.0f;
Vector2f deplacement = Scale(direction, speed);

// Nouvelle position
playerPosition = Translate(playerPosition, deplacement);


---

### 7. Interpolation Linéaire (LERP)

*Concept* : Transition progressive entre deux valeurs.

*Formule* : LERP(a, b, t) = a + (b - a) × t

*Exemples visuels* :


t = 0.0  →  ●---------------○  (Position A)
t = 0.25 →  ---●------------○  (25% du chemin)
t = 0.5  →  -------●--------○  (Milieu)
t = 0.75 →  -----------●----○  (75% du chemin)
t = 1.0  →  ---------------●  (Position B)


*Applications* :

1. *Animation de déplacement* :
   cpp
   for (float t = 0.0f; t <= 1.0f; t += 0.01f) {
       Vector2f current = Lerp(start, end, t);
       DrawSprite(position, current);
       Sleep(16);  // 60 FPS
   }
   

2. *Fondu de couleurs* :
   cpp
   Color ColorLerp(Color c1, Color c2, float t) {
       return {
           c1.r + (c2.r - c1.r) * t,
           c1.g + (c2.g - c1.g) * t,
           c1.b + (c2.b - c1.b) * t
       };
   }
   

3. *Camera smooth follow* :
   cpp
   cameraPosition = Lerp(cameraPosition, playerPosition, 0.1f);
   

---

## 🔑 Concepts Clés

### 1. Header Guards

*Problème* : Inclusion multiple du même fichier.

cpp
// Sans protection
#include "point.h"
#include "vector.h"  // Inclut aussi point.h
// → Erreur : Point2f défini deux fois !


*Solution* : Gardes d'inclusion

cpp
#ifndef POINT_H    // Si POINT_H n'est pas défini
#define POINT_H    // Le définir

struct Point2f {
    float x, y;
};

#endif  // Fin de la protection


*Effet* : Le contenu n'est inclus qu'une seule fois par fichier.

---

### 2. Déclaration Anticipée (Forward Declaration)

*Problème* : Dépendances circulaires.

cpp
// point.h inclut vector.h
// vector.h inclut point.h
// → Boucle infinie !


*Solution* : Déclaration sans définition

cpp
// vector.h
struct Point2f;  // "Il existe un type Point2f quelque part"

struct Vector2f {
    float x, y;
};

Vector2f MakeV2f(const Point2f& a, const Point2f& b);


*Quand l'utiliser* : Quand on a besoin du *nom* du type mais pas de sa *structure interne*.

---

### 3. Const-Correctness

*Principe* : Indiquer clairement ce qui peut être modifié ou non.

cpp
// ✅ BON : Intention claire
void Read(const Point2f& p);   // Lecture seule
void Modify(Point2f& p);        // Modification attendue

// ❌ ÉVITER : Ambigu
void Process(Point2f& p);  // Modifie ou pas ?


*Niveaux de const* :

cpp
const Point2f* p1;        // Objet constant, pointeur modifiable
Point2f* const p2;        // Pointeur constant, objet modifiable
const Point2f* const p3;  // Les deux constants


*Mémorisation* : Lire de *droite à gauche*.

---

### 4. Compilation Séparée

*But* : Diviser le code en modules réutilisables.

*Processus* :


1. PRÉPROCESSEUR
   ├─ Inclut les headers (#include)
   ├─ Remplace les macros (#define)
   └─ Supprime les commentaires

2. COMPILATION
   ├─ point.cpp  → point.o
   ├─ vector.cpp → vector.o
   └─ main.cpp   → main.o

3. ÉDITION DE LIENS (Linking)
   point.o + vector.o + main.o → geometry (exécutable)


*Avantages* :
- ✅ Compilation incrémentale (recompiler seulement ce qui change)
- ✅ Modularité
- ✅ Réutilisabilité

---

### 5. Fichiers .h vs .cpp

| Aspect | Fichier .h (Header) | Fichier .cpp (Source) |
|--------|---------------------|----------------------|
| *Contenu* | Déclarations | Implémentations |
| *Inclusion* | Inclus partout | Jamais inclus |
| *Compilation* | Non compilé seul | Compilé en .o |
| *But* | Interface publique | Détails internes |

*Exemple* :

cpp
// point.h - CE QU'ON PEUT FAIRE
struct Point2f { float x, y; };
Point2f MakeP2f(float x, float y);

// point.cpp - COMMENT ÇA MARCHE
Point2f MakeP2f(float x, float y) {
    Point2f p;
    p.x = x;
    p.y = y;
    return p;
}


---

## 🐛 Résolution de Problèmes

### Erreur : "undefined reference to..."

*Symptôme* :

undefined reference to `MakeP2f(float, float)'


*Cause* : Fichier .cpp non compilé ou non lié.

*Solutions* :
1. Vérifier la commande de compilation :
   bash
   g++ main.cpp point.cpp vector.cpp -o geometry
   #            ^^^^^^^^^  ^^^^^^^^^^
   #            N'oubliez pas ces fichiers !
   

2. Si vous utilisez un Makefile, vérifier SOURCES.

---

### Erreur : "multiple definition of..."

*Symptôme* :

multiple definition of `MakeP2f(float, float)'


*Cause* : Fonction définie dans un .h et le .h est inclus plusieurs fois.

*Solution* : Déplacer l'implémentation dans un .cpp.

cpp
// ❌ MAL - Dans point.h
Point2f MakeP2f(float x, float y) {
    Point2f p;
    p.x = x;
    p.y = y;
    return p;
}

// ✅ BIEN - Dans point.cpp
Point2f MakeP2f(float x, float y) {
    Point2f p;
    p.x = x;
    p.y = y;
    return p;
}


---

### Erreur : "no matching function for call to..."

*Symptôme* :

no matching function for call to 'Translate(Point2f&, int, int)'


*Cause* : Types de paramètres incorrects.

*Solution* : Vérifier les types (souvent int vs float).

cpp
// ❌ ERREUR
Point2f p = Translate(point, 10, 20);  // int

// ✅ CORRECT
Point2f p = Translate(point, 10.0f, 20.0f);  // float


---

### Erreur : "Point2f does not name a type"

*Symptôme* :

error: 'Point2f' does not name a type


*Causes possibles* :
1. Oubli d'inclure le header :
   cpp
   #include "point.h"  // Ajouter cette ligne
   

2. Ordre d'inclusion incorrect :
   cpp
   // ❌ MAL
   #include "vector.h"  // Utilise Point2f
   #include "point.h"   // Définit Point2f
   
   // ✅ BIEN
   #include "point.h"
   #include "vector.h"
   

3. Header guard mal écrit.

---

### Avertissement : "unused variable"

*Symptôme* :

warning: unused variable 'p' [-Wunused-variable]


*Cause* : Variable déclarée mais jamais utilisée.

*Solutions* :
1. Supprimer la variable
2. L'utiliser
3. Préfixer avec _ si intentionnel : Point2f _p;

---

### Performance : Programme lent

*Symptômes* : Le programme met du temps à s'exécuter.

*Causes* :
1. *Passage par valeur de grandes structures*
   cpp
   // ❌ LENT : Copie à chaque appel
   void Process(Point2f p);
   
   // ✅ RAPIDE : Aucune copie
   void Process(const Point2f& p);
   

2. *Calculs répétés* :
   cpp
   // ❌ LENT : Calcule 3 fois
   if (Length(v) > 0 && Length(v) < 10 && Length(v) != 5)
   
   // ✅ RAPIDE : Calcule 1 fois
   float len = Length(v);
   if (len > 0 && len < 10 && len != 5)
   

---

## 🤝 Contribuer

Vous souhaitez améliorer ce projet ? Voici comment procéder :

### 1. Idées d'Améliorations

- ➕ Ajouter des structures 3D (Point3f, Vector3f)
- 🎨 Implémenter une structure Color
- 📐 Créer une structure Rectangle ou Circle
- 🧮 Ajouter des fonctions matricielles
- 🎯 Ajouter des tests unitaires

### 2. Structure de Contribution

cpp
// Exemple : Ajouter une fonction Distance
// Dans point.h :
float Distance(const Point2f& a, const Point2f& b);

// Dans point.cpp :
float Distance(const Point2f& a, const Point2f& b) {
    Vector2f v = MakeV2f(a, b);
    return Length(v);
}

// Dans main.cpp (test) :
Point2f p1 = MakeP2f(0, 0);
Point2f p2 = MakeP2f(3, 4);
Print("Distance:", Distance(p1, p2));  // 5.0


### 3. Conventions de Code

- *Nommage* :
  - Structures : PascalCase (Point2f)
  - Fonctions : PascalCase (MakeP2f)
  - Variables : camelCase (positionX)
  
- *Formatage* :
  - Indentation : 4 espaces
  - Accolades : Style K&R modifié
  - Ligne max : 100 caractères

- *Commentaires* :
  cpp
  // Commentaire d'une ligne
  
  /**
   * Commentaire multi-lignes
   * pour les fonctions importantes
   */
  

---

## 📜 Licence

Ce projet est fourni à des fins *éducatives* sous licence MIT.


MIT License

Copyright (c) 2024 Rihen School in Software Engineering