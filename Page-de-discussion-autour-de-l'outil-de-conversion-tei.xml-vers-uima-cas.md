# Welcome to the converter_for_inception wiki!
Ce wiki permet de récolter les retours utilisateurs p.r. à l'outil de conversion InceptionConverter créé par Louis Estève et disponible, pour l'instant, sur son github : [https://github.com/LouisEsteve/inception_converter_applet](https://github.com/LouisEsteve/inception_converter_applet)

## Choix des balises à ne pas prendre en compte 
Ce serait bien de pouvoir sélectionner plusieurs balises à supprimer en un clic car avec toutes les balises contenues dans le teiHeader, il faut faire plein de clics qu'il faut à chaque fois valider... 

## Transformation de balises XML avec attributs en annotation
En testant le convertisseur sur un fichier contenant des balises avec des attributs comme :
  <s type="phrase consigne" rend="glued" n="3">Elle habitait dans cette maison depuis longtemps.</s>
le fichier généré en sortie a conservé le type d'annotation mais seulement les deux derniers attributs (ici rend et n) : 
  <custom:s xmi:id="83" rend="glued" n="3" begin="2228" end="2287" sofa="1"/>
Or ces informations font partie intégrante des annotations. Il faudrait qu'elles puissent être conservées sous la forme de traits associées à l'unité annotée, par ex : 
  <custom:s xmi:id="83" type="phrase consigne" rend="glued" n="3" begin="2228" end="2287" sofa="1"/>