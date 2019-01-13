# Eclairage pour macro-photo sous-marine

![petite langouste](https://github.com/mbouyer/macro_light/blob/master/images/PC302148.JPG)

La photo sous-marine amateur de petit sujets (avec un appareil en mode macro) pose un problème d'eclairage, le sujet se trouvant dans l'ombre de l'appareil photo. Ce projet propose de fabriquer un anneau de LEDs qui se fixe sur l'objectif de l'appareil, pour éclairer les sujets proches (pour les sujets plus éloignés il faut privilégier un éclairage déporté).

L'éclairage est fait par 6 leds Cree J-Series 2835:JE2835AWT-00-0000-000A0HG940E.
Un courant de 50mA devrait donner un flux lumineux de 6x24lm, ce qui devrait être suffisant pour éclairer à quelque centimètres. Les 6 LEDs montées en série nécessitent un voltage d'environ 3x6=18V (en pratique moins, à 50mA chaque LED devrait avoir environ 2,8V à ses bornes). L'alimentation par pile nécessite donc un convertisseur step-up.

[schema de l'alimentation](https://github.com/mbouyer/macro_light/blob/master/power.pdf)

L'alimentation est réalisée autour d'un circuit microchip MCP1662. Il peut fournir une tension de sortie jusqu'a 36V pour une alimentation entre 2,4 et 5,5V (ce qui permet de l'alimenter avec 2 ou 3 piles alcalines AAA). Le schema est largement repris du datasheet constructeur. L'arret/marche est réalisé par un interrupteur ILS, qui sera commandé à distance par un aimant (cela permet de faire une commande à travers une parroi sans problème d'étanchéité - solution classique pour le matériel de plongée :). La régulation du courant dans les LEDs se fait à travers 3 résistances en parallèle (R2-R3-R4), ceci pour faciliter un ajustement éventuel de l'intensité lors des tests.

Les LEDs sont soudées sur de petit PCBs individuels, qui sont ensuite reliés entre eux par des fils. l'ILS est également soudée sur fils pour la placer entre deux LEDs sur l'anneau.

L'anneau supportant l'électronique est conçu avec le logiciel openscad (fichier openscad/ring.scad), et réalisé avec une imprimante 3D Ultimaker. Il contient des petit plots pour positioner et incliner les LEDs. Il se monte sur l'objectif du caisson de l'appareil photo (diamètre 75,5mm). L'intérieur de l'anneau est légèrement conique pour qu'il se bloque sur l'objectif.
Un second anneau (openscad/suppport_aimant.scad) viens se clipser sur le premier et supporte l'aimant. La rotation de cet anneau déplace l'aimant sur l'ILS et permet allumer/éteindre.

Anneau supportant l'électronique, avec l'électronique installée (les PCBs sont maintenus par des points de glue)
![anneau électronique](https://github.com/mbouyer/macro_light/blob/master/images/PC192005.JPG)
il ne reste plus qu'a couler une résine époxy transparente pour le rendre étanche. L'utilisation d'une cloche à vide permet d´éliminer les bulles.
![coulage résine 1](https://github.com/mbouyer/macro_light/blob/master/images/PC192008.JPG)

Un boitier 3 piles AAA (diamètre 22mm) se loge dans un T PVC de plomberie diamètre 32. Un bouchon fileté sera collé sur chaque extrémité du T, l'électronique s'insère dans l'orifice suppérieur du T et est maintenu par de la résine époxy. Pour permettre le coulage sans remplir tout le T, il faut confectionner un bouchon diamètre 32 à placer au fond du T (ici réalisé avec un rebut de PCB mais du plastique ou du bois ferait l'affaire). 2 petit trous permettent le passage des fils.
![T avec bouchon](https://github.com/mbouyer/macro_light/blob/master/images/PC202010.JPG)
![électronique sur le T](https://github.com/mbouyer/macro_light/blob/master/images/PC202013.JPG)

A cette occasion on peut aussi coller l'aimant sur son support avec la résine (attention à son orientation: il faut faire des tests pour trouver la meilleure orientation)
![coulage 2](https://github.com/mbouyer/macro_light/blob/master/images/PC202012.JPG)
![collage aimant](https://github.com/mbouyer/macro_light/blob/master/images/PC202014.JPG)

Voici l'ensemble assemblé et monté sur le caisson de l'appareil photo:
![fini éteint](https://github.com/mbouyer/macro_light/blob/master/images/PC212019.JPG)
![fini allumé](https://github.com/mbouyer/macro_light/blob/master/images/PC212020.JPG)

Et voici deux exemples de photo, sans et avec l'éclairage
![test éteint](https://github.com/mbouyer/macro_light/blob/master/images/PC212021.JPG)
![test allumé](https://github.com/mbouyer/macro_light/blob/master/images/PC212023.JPG)