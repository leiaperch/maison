<p align="center"><img src="docs/images/banner.jpg" alt="Maison : un salon meublé d'une banquette verte, d'un fauteuil et d'une lampe" width="100%"></p>

<h1 align="center">Maison</h1>

<p align="center">Une maison vide qui se meuble au fil du scroll.<br>
Un gabarit de landing pour une marque d'objets, avec Three.js, GSAP et Lenis.<br>
<a href="https://www.altaxia.fr/maison/">Démo en ligne</a> · <a href="https://www.altaxia.fr/projets/maison/">Page du projet</a> · <a href="README.md">Read in English</a></p>

Chaque pièce est la vidéo d'un lieu vide, filmé en panoramique lent. Le scroll déplace la caméra, et les meubles apparaissent dans la perspective du plan, avec leur ombre au sol. Un couloir mène d'une pièce à l'autre.

| | |
|---|---|
| ![Salon en fin de journée, avec une banquette verte](docs/images/living-room-day.jpg) | ![Le même salon la nuit](docs/images/living-room-night.jpg) |
| **Le jour**, avec le soleil à travers les rideaux. | **La nuit**, où chaque pièce a été refilmée lampes allumées. |
| ![Cuisine avec une table et deux chaises](docs/images/kitchen.jpg) | ![Terrasse avec des chaises au bord de la piscine](docs/images/terrace.jpg) |
| **La cuisine**, l'une des cinq pièces. | **La terrasse**, à la fin de la visite. |

## Ce qu'on peut y faire

- Traverser le salon, la cuisine, la chambre, la salle de bain et la terrasse en scrollant
- Cliquer sur un objet pour que la caméra s'approche et que son panneau s'ouvre
- Choisir son modèle, son cuir, son bois, son métal ou son tissu, et voir le prix changer
- Le déplacer au sol et le tourner à la souris
- Passer toute la maison en mode nuit

![Panneau du fauteuil, avec les cuirs, les bois et le prix](docs/images/armchair.jpg)

## Poser de la 3D dans une vidéo

Un objet 3D a l'air collé dès que sa perspective diffère de celle du plan. Chaque pièce a donc son propre calage de caméra.

```mermaid
flowchart LR
    V["Vidéo de la pièce"] --> T["Suivi du mouvement<br>dérive image par image"]
    V --> C["Calage de la caméra<br>champ, hauteur, inclinaison"]
    S["Scroll"] --> F["Image courante"]
    F --> T
    T --> K["Caméra Three.js"]
    C --> K
    K --> R["Objets et ombres<br>par-dessus la vidéo"]
    F --> R
```

- **Mouvement.** `tools/track_pan.py` mesure le panoramique image par image avec OpenCV et l'écrit dans un fichier JSON, un par clip.
- **Caméra.** L'horizon vient des points de fuite de deux plinthes à angle droit. Un objet connu, comme un plan de travail, donne la hauteur de la caméra en mètres.
- **Lumière.** Le soleil, la lumière ambiante et les lampes se règlent pièce par pièce, de jour et de nuit.
- **Lecture au scroll.** Les vidéos ont une image clé toutes les 8 images sur ordinateur et toutes les 4 sur mobile, pour que l'aller-retour reste fluide.

## Lancer le projet

```bash
npm install
python tools/fetch_assets.py   # modèles et éclairages de Poly Haven
npm run dev                    # http://localhost:5188
npm run build
```

Les modèles 3D ne sont pas dans le dépôt. Le script les télécharge depuis Poly Haven.

## L'adapter

Les pièces, les objets, les matières, les prix et les textes sont tous dans [`src/content.js`](src/content.js). Une nouvelle marque est un nouveau fichier de contenu. Une nouvelle pièce demande aussi un clip, son fichier de suivi et son calage de caméra.

| Fichier | Rôle |
|---|---|
| `src/content.js` | Pièces, objets, matières et textes |
| `src/scene.js` | Scène Three.js, lumières, ombres et caméra |
| `src/scrub.js` | Vidéo pilotée par le scroll |
| `src/main.js` | Visite, panneau, mode nuit et navigation |
| `tools/` | Suivi, calage de caméra et contrôles |

## Crédits et droits

Conception et code : Léïa Percherancier. La marque et ses prix sont fictifs.

Modèles et éclairages : [Poly Haven](https://polyhaven.com) (CC0). Vidéos des pièces : générées avec Kling. Polices : Fraunces et Inter (SIL Open Font License).

Pas de licence libre. Le code se lit librement ; pour le réutiliser, me demander avant.
