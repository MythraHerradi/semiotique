
# Observations

![image de reference](./image_plot.png)

## Analyse de la répartition chromatique du corpus

**1. Une structuration en pôles chromatiques distincts**
L'observation de la répartition spatiale sur l'axe des teintes (*hue*) révèle une structuration apparente en trois concentrations distinctes, alors que l'axe de la saturation présente une distribution beaucoup plus continue. Ces trois pôles s'organisent autour des dominantes rouge/jaune, d'un large spectre allant du cyan au bleu profond, et du rouge/mauve. Cette tripartition est particulièrement nette et saillante sur les images présentant une forte saturation. 

**2. Le comportement de la saturation et l'illusion de continuum**
En deçà d'un seuil de saturation (autour de 50), l'espace interstitiel entre ces pôles semble se combler. Toutefois, ce phénomène ne traduit pas l'apparition de nouvelles familles de couleurs, mais plutôt un effet d'achromatisme. À mesure que la saturation s'approche de zéro, les images tendent vers le gris, le noir ou le blanc. Mathématiquement, la valeur de la teinte (*hue*) d'une image désaturée perd de sa pertinence, créant un "bruit" statistique au bas du graphique qui donne l'illusion d'un continuum chromatique.

**3. L'asymétrie des masses et le poids visuel**
Au-delà de la position des couleurs, le graphique révèle une forte asymétrie dans la densité du corpus. On observe une concentration massive et particulièrement lourde dans le quadrant inférieur gauche (teintes de 0 à 50, saturation de 0 à 50). Cet amas écrasant indique que la dominante absolue du corpus se situe dans des ambiances chaudes, sombres ou fortement délavées, créant un poids visuel qui déséquilibre la composition globale par rapport aux autres pôles beaucoup plus clairsemés.

**4. Résolution bipolaire et sémiotique du vide**
Si l'on appréhende le spectre des teintes dans sa dimension circulaire (le cercle chromatique) et non linéaire, la tripartition initiale se résout en une stricte bipartition. Les pôles « rouge/jaune » et « rouge/mauve », situés aux deux extrémités du graphique, se rejoignent pour former un seul et même grand ensemble dialectiquement opposé au pôle des cyans/bleus. 

De plus, cette opposition est accentuée par un vide signifiant : l'absence presque totale d'images dans le spectre des verts (entre 60 et 170 sur l'axe des teintes). La densité écrasante d'images dans les tons chauds et désaturés ancre visuellement le corpus dans les teintes de la chair. D'un point de vue sémiotique, cette asymétrie, couplée à l'absence radicale de vert (le végétal, le naturel), prend tout son sens pour une composition visuelle. Dans le cadre de ce projet, cette opposition bipolaire entre la carnation (les rouges/jaunes et magentas fusionnés) et le pôle des bleus/cyans (les teintes de l'écran, de la lumière numérique et du réseau) permet de traduire plastiquement la tension entre l'organique (même artificiel) et l'espace technologique.

5. Projection cylindrique : Confirmation spatiale et hégémonie du pôle chaud

Le passage à une modélisation tridimensionnelle cylindrique, [que l'on peut voir ici](./drag_plot_3d.html), vient valider de manière éclatante l'hypothèse de la bipartition. En respectant la topologie naturelle de la couleur (où l'angle définit la teinte, le rayon la saturation, et l'axe vertical la luminosité), les extrémités du spectre se rejoignent physiquement : le mur d'images rouges fusionne avec celui des magentas pour ne former qu'un seul et vaste continent chromatique. Cependant, cette vue spatiale met en exergue une dynamique de volume inédite : le pôle rouge n'est pas seulement présent, il est hégémonique. L'amas d'images gravitant autour de cet axe chaud forme une densité écrasante qui occupe presque toute la hauteur du cylindre, de l'obscurité à la lumière. À l'inverse, le pôle bleu apparaît beaucoup plus clairsemé, fragmenté, presque fantomatique. Enfin, on remarque que le centre géométrique du cylindre agit comme un axe de gravité massif : une grande partie des images s'y agglutinent, formant un épais pilier central de tons sombres et désaturés. Le corpus est donc littéralement "ancré" par la densité de la chair (le volume rouge) et l'obscurité (le pilier central), tandis que la couleur technologique (le bleu) ne survit qu'à l'état d'éclats épars en périphérie.

6. Validation statistique et fracture lumineuse (Analyse du CSV)

![graphiques csv](./Code_Genrated_Image.png)

L'analyse statistique des données brutes du corpus (363 entrées) vient confirmer et quantifier les observations spatiales précédentes, tout en révélant une nouvelle dynamique sur l'axe de la luminosité :L'hégémonie de la carnation : La moyenne des canaux RGB sur l'ensemble du corpus montre une suprématie claire du rouge ($138.8/255$) sur le vert ($122.1$) et le bleu ($113.0$). La distribution des teintes confirme un pic massif et écrasant entre les valeurs 0 et 50 (rouges, oranges et tons chair), dont le volume est plus de deux fois supérieur à celui du pôle bleu. L'asymétrie ressentie visuellement est donc une réalité mathématique.La quantification du « vide vert » : Sur le spectre allant du jaune-vert au cyan-vert (valeurs de 60 à 170 sur l'axe des teintes), on ne recense que 34 images, soit à peine $9.3\%$ du corpus. Le rejet chromatique du végétal et du naturel est par conséquent quasi absolu (près de $91\%$ des images l'excluent).Le clair-obscur esthétique (Chiaroscuro) : L'étude de l'axe de la luminosité révèle une répartition qui n'est pas en cloche, mais bimodale. Le corpus se fracture entre un groupe d'images très sombres (pic de luminosité autour de 20-30) et un groupe surexposé (pic autour de 60-70), avec un déficit très net d'images aux valeurs moyennes. Cette absence de neutralité ou de demi-teintes traduit une tension lumineuse radicale : des zones d'ombres profondes percées par des éclats intenses.
