# **Systeme embarqué:**
Jetson nano Dev kit, utiliser se SBC permet l'utilisation de librairies metant à profit le GPU qui n'éxiste pas sur un raspberry pi, une version du materiel adaptée au SBC raspberry pi doit étre envisageable , en effet un des objectifs point de vue logiciel est,à terme, de se passer de l'acceleration materielle GPU proposée par le SBC NVIDIA.

# **Entrée et sorties du module:**

**Le module doit comporter:**
* Une interface graphique utilisateur agencé autour d'un ecran OLED 1,3 pouces et d'un bouton encodeur integrant une led RGB
* Une entrée GATE compatible aux standards Euro-Rack ,triggant la 'lecture du sample'
* Une sortie audio (avec son potentiometre de volume) mono (privilegier une sortie mono?)
* Un certain nombre d'entrée cv compatible au format Euro-Rack (5!?)

Bien que compatible aux standard, nos entrées CV et GATE devront etre fortement tolérantes (+/-24v) ouvrant un champ de possibilitées d'interconnections plus la large que le monde des Synthés modulaires Euro-Rack

# **Choix de conception:**
l'épaisseur de 30mm du DevKit impose une largeur de 8 hp (ou 20...) à la facade du module.

le devkit jetson nano de dispose pas de sortie audio analogique un dac I2S doit etre présent sur la board [PCM5102 ](https://www.afrinmanq.com/index.php?main_page=product_info&products_id=621831) semble étre adapte.


 



