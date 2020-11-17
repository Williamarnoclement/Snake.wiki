# PRELUDE

Dans le cadre de nos études en IUT Informatique, j'ai eu l'opportunité de réaliser un jeu du serpent, dit Snake, à l'aide du langage C et de la librairie graphique mise sposition par notre établissement. Basée sur la librairies X11, cette dernière permet de manipuler une interface graphique à partir d'appels à partir de fonctions préconçues. Notre objectif pour la réalisation de notre travail était de continuer notre apprentissage pour une bonne maîtrise du langage C

# LE PROJET ET SES CONTRAINTES

Le  jeu  du  serpent  est  un  jeux  vidéo  dans  lequel  je  serpent  doit  manger  des pastilles  pour grandir, tout en essayant de ne jamais se mordre la queue. Le cœur du gameplay consiste donc à manger un maximum de pastilles en un minimum de temps. Mais  un  élément  perturbateur  vient  se  confronter  au serpent:il  grandit à chaque  pastille avalée. Dans  un  premier  temps,  j'ai  dû  procéder  à  une  lecture  du  cahier  des  charge dont voici ci-dessous les contraintes imposées pour la réalisation de notre projet.
•Le terrain de jeu doit prendre la forme d’une grille de 40 lignes sur 60 colonnes.
•Le  serpent-incarné  par  le  joueur-doit  parcourir  le  terrain  en  essayant  de « manger » le plus de pastilles qui sont posées aléatoirement au début de la partie, elles sont aux nombres de 5. Lorsqu’une pastille est mangée, une nouvelle apparaît aléatoirement également.
•Le  serpent  qui  possède  10  segments  de  base,  prend  2  segments  en  plus  à chaque fois qu’il mange une pastille.
•Le joueur peut changer de direction grâce aux touches « haut », « bas », « gauche » et « droite » du clavier.
•Le joueur doit pouvoir voir le temps écoulé depuis le début de la partie, ainsi que son score.En plus de ces contrainte s'ajoute une notion supplémentaire que j'ai choisi:l'accélération de la vitesse du serpent au fur et à mesure de son aventure.

# PREMIÈRE ÉBAUCHE ET MODÉLISATION DU SYSTÈME

Suite à l'évaluation du cahier des charge, j'ai réalisé une première modélisation de la structure de notre jeu. Comme  vous  pouvez  le  constater  à  la  lecture  de  cette  première  ébauche,  je suis parti  sur une  successions de  notions  interconnectées  les  unes  avec  les  autres.  L'objectif était  à  ce  moment  de  déterminer  les  différentes  parties à mettre  en  place  dans  le  code  du Snake. La  première  étape  a  donc  été  de  coder  le  fichier  Main -le  centre  opérationnel  de  notre programme-duquel seront gérés l'affichage de la fenêtre et la gestion des touches.

## LA TÊTE DU SERPENT

Dans un premier temps, notre objectif est d'afficher la tête du serpent, représentée par un carré jaune. Celui-ci se déplace de case en case, à chaque fois que le joueur appuie sur une touche directionnelle. A l'aide de la fonction native de la librairie graphique ToucheEnAttente() nous sommes capable de réceptionner une information à l'instant ou la touche est pressée : ceci réduit le temps de latence.
Néanmoins, pour faire en sorte que le serpent se s'arrête plus, et qu'il avance constamment, j'ai décidé d'ancrer sous forme de variable la direction actuelle du serpent. Autrement dit, la dernière touche pressée dit à la tête du serment si elle doit se déplacer à gauche, à droite, en haut ou en bas.

## LA QUEUE DU SERPENT

Suite à la réussite de cette étape, je voulais continuer sur ma lancé en ajoutant la queue au serpent, cependant, après plusieurs tentatives infructueuses, un problème de taille se présentait devant nous : devions nous utiliser un tableau de structure ou un tableau multidimensionnel ? J'ai alors décidé de reporter cette étape de quelques jours pour me laisser le temps de la réflexion. Pour continuer, j'ai réalisé le timer grâce à la fonction Microsecondes(), elle nous permet de calculer le temps que le joueur a mis dès lors qu’il a lancé la partie, jusqu’au moment où la partie s’arrête.

A la base, j'étais allé sur l'idée d'utiliser la fonction Microsecondes() en convertissant en temps réel le résultat de la dite fonction sous forme de chaîne de caractères, puis de récupérer une à une les valeurs qui m'intéressaient. Néanmoins, cette idée n'a pas aboutie car :
•cette solution était lourde et peu optimisée
•la fonction ne semblait se réinitialiser qu'à chaque compilation et non à chaque nouvelle exécution 
•enfin, récupérer chaque valeur de la chaîne de caractère -string-était une étape longue et difficile à mettre en œuvre à partir du moment où les valeurs changeaient à chaque exécution.

C'est pourquoi j'ai décidé d'utiliser une nouvelle variable: à savoir la variable secondes, qui va s'incrémenter en fonction de microsecondes()et de la variable suivant,elle-même incrémentée par la constante définie CYCLE.

Néanmoins, un problème subsistait: la vitesse du serpent était contrainte : le serpent avançait toutes les secondes. Afin d'accélérer sa vitesse, je me suis appliqué à séparer le timer de la vitesse du serpent. Ainsi, la vitesse du serpent n'était plus dépendante de la variable suivant mais était influencée par la variable celerite. Le timer est enfin prêt, je peux désormais reprendre où nous je m'étais arrêté : réaliser la queue du serpent.

Pour ce faire, j'ai dans un premier temps essayé avec un tableau multidimensionnel, de type queue[taille][2], dans la deuxième dimension nous y avions mis stockés les positions Y et X, bien que les résultats aient été plutôt concluant, je me suis rendu compte que la queue était « un bloc » et non pas une multitude de segment indépendant.

Prenant conscience de cette faille, j'ai décidé de revoir ma façon de concevoir la queue puis j'en ai conclu qu'il fallait abandonner le tableau multidimensionnel pour une structure, cette solution sera plus concluante puisqu'elle permet de faire de chaque composant de la queue une partie indépendante. On peut ainsi retravailler une à une les valeurs correspondantes des positions X actuelle, Y actuelle;mais aussi et surtout user des anciennes valeurs de X et Y.

Nous avons pu grâce à cette structure jouer avec les positions successives que le Snake aura parcouru, ce qui rendra plus facile l’ajout de nouveaux segments et surtout la prise de virage

## COLLISIONS ET SCORE

Suite à cette étape qui aura été la plus laborieuse du projet, j'ai pu mettre en place le système de collision. Le principe de collision est simple : lorsque la tête du serpent touche une partie de sa queue, ou lorsque la tête sort du terrain, c’est-à-dire la zone délimitée en vert, le joueur a perdu et obtient son score et son temps de réalisation. Puis viens l’ajout du score, cette étape a été mise en place grâce à notre fonction currentScore(). L’ajout c’est fait de la manière suivante : lorsque le snake « mange » une pastille, l’utilisateur voit son score évolué de 5 points et la queue son nombre de segments augmenté de deux.

## PAUSE: OU COMMENT METTRE LE JEU EN ATTENTE

Pour réaliser la gestion de la pause, je suis parti du principe très rependu que lorsque le joueur qui est alors en pleine partie appuie sur la touche « espace », le jeu se met en pause. J'ai donc réalisé un code portant sur le même principe en déclarant une variable nommé pause, qui lorsque celle-ci sera égale à 1, le jeu continuera à jouer, sinon le jeu se met en pause.
Une fonction nommée paused() servira quant à elle à prévenir le joueur que la partie est en pause. Si le joueur souhaite reprendre la partie, il n’aura qu’à appuyer de nouveau sur la touche « espace ».

## GAME OVER

Pour finir ce projet, j'ai mis en place une fonction qui annonce la fin de la partie. Dans un premier temps j'ai créé une variable nommée still_playing, si celle-ci est égale à 0, cela veut dire que le joueur à partie et si elle est égale à 1 cela veut dire que la partie continue.
L’affichage et le décor du GameOver est effectué grâce à la fonction gameOver().Cette dernière fonction achève mon projet, ceci sera le dernier élément mit en place pour réaliser à bien l’objectif qui m'a été donné. J’espère que vous prendrez autant de plaisir à jouer à notre Snake que j'ai pris à le réaliser.


