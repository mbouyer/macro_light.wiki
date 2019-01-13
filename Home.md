# Eclairage pour macro-photo sous-marine

![petite langouste](https://github.com/mbouyer/macro_light/blob/master/images/PC302148.JPG)

La photo sous-marine amateur de petit sujets (avec un appareil en mode macro) pose un problème d'eclairage, le sujet se trouvant dans l'ombre de l'appareil photo. Ce projet propose de fabriquer un anneau de LEDs qui se fixe sur l'objectif de l'appareil, pour éclairer les sujets proches (pour les sujets plus éloignés il faut privilégier un éclairage déporté).

L'éclairage est fait par 6 leds Cree J-Series 2835:JE2835AWT-00-0000-000A0HG940E.
Un courant de 50mA devrait donner un flux lumineux de 6x24lm, ce qui devrait être suffisant pour éclairer à quelque centimètres. Les 6 LEDs montées en série nécessitent un voltage d'environ 3x6=18V (en pratique moins, à 50mA chaque LED devrait avoir environ 2,8V à ses bornes). L'alimentation par pile nécessite donc un convertisseur step-up.

[https://github.com/mbouyer/macro_light/blob/master/power.pdf](schema de l'alimentation)

L'alimentation est réalisée autour d'un circuit microchip MCP1662. Il peut fournir une tension de sortie jusqu'a 36V pour une alimentation entre 2,4 et 5,5V (ce qui permet de l'alimenter avec 2 ou 3 piles alcalines AAA). Le schema est largement repris du datasheet constructeur. L'arret/marche est réalisé par un interrupteur ILS, qui sera commandé à distance par un aimant (cela permet de faire une commande à travers une parroi sans problème d'étanchéité - solution classique pour le matériel de plongée :). 