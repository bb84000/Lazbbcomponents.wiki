# Composants Lazarus 

[Goto English home page](https://github.com/bb84000/Lazbbcomponents/wiki/)<br>
[Aller à LazbbAstroComponents](#astro)

## Paquet LazbbComponents<br>

Composants supplémentaires ayant des propriétés non disponibles dsans ceux de Lazarus/FPC  

**TSCrollButton** : Bouton à défilement de texte (Descendant de TSpeedbutton)<br>
**TSCrollLabel** : Label à défilement de texte (Descendant de TLabel)<br>
**TColorPicker** : Choix de couleurs similaire à celui de l'inspecteur de composants
               (combo box de couleurs plus bouton d'appel du dialogue de couleurs)<br>
**TCheckBoxX** :  Case à cocher multifonctions : carré coloré, croix, coche, image.<br> 
**TitlePanel** : Panel avec un titre comme une GroupBox. Couleur de bordure et alignement du titre modifiables  

### Propriétés de TSCrollButton et and TScrollLabel

  **Scrolling** (True or false): Active ou désactive le défilement du texte. 
            Si le texte est plus court que la largeur du bouton, le défilement 
			ne s'active pas. Par défaut "false" le défilement n'est pas activé.<br>
  **ScrollInterval** (ms): Détermine la vitesse du défilement. Plus la valeur est 
            faible, plus le défilement est rapide. Une valeur trop faible ne
			permet pas un défilement fluide, le processeur n'ayant pas le temps
			d'effectuer le traitement dans le temps imparti. par défaut 50 ms.<br>
  **ScrollAutoString** (string): Caractères ajoutés entre la fin du texte et le début
            du texte suivant lors du défilement. Par défaut "...".<br> 
  **ScrollGraph** (True or false): Active le défilement graphique (pixel par pixel)
            ou texte(caractère par caractère). Par défaut "graphique".<br>
  **ScrollStep** (number): Pas du défilement (caractère ou pixel selon le mode choisi)
            Par défaut 1.<br>
  **ScrollDirection** : sens de défilement, gauche à droite ou droite à gauche. Par 
            défaut, défilement de gauche à droite. 

### Propriétés de TcolorPicker

  Les couleurs de base, ainsi que leurs identifiants ne peuvent pas être changés.<br>
    Le texte sélectionné n'est pas éditable. Pour changer la coueur  sélectionnée, utiliser
  le dialogue de couleurs ou coller une couleur avec le menu popup. Une couleur invalide
  n'est pas prise en compte.<br>
  Les couleurs qui ne sont pas de base s'ajoutent à la fin de la liste.<br>  
  Comme avec la combo box de base, la hauteur du composant dépend de la hauteur des items.<br>
  Le dialogue de couleurs est localisé par le système d'exploitation.

  **Color** (TColor): Couleur initiale<br>
  **MnuCopyCaption**, **MnuPasteCaption** (String): permet une localisation du menu popup

### Propriétés de TCheckBoxX

  **CheckBoxType** : carré, croix, coche, image.<br>
  **CheckboxColor** (Tcolor) : couleur du carré
 
### Propriétés de TitlePanel

  **Alignment** : Position du titre sur la boîte : gauche, droite ou centre<br>
  **BorderColor** (Tcolor) : Couleur de la bordure


<h2 id="astro">Paquet LazbbAstroComponents</h2>

**TSuntime** : Fournit les heures de lever, de zénith et de coucher du soleil pour une date donnée.<br>
**TMoonphases** : Fournit les phases de la lune, avec les heures d'apparition, pour une année donnée 

### Propriétés de TSuntime

   **Sundate** (TDateTime) : Jour sélectionné<br>
   **TimeZone** (Double) : Décalage horaire en heures<br>
   **DST** (Double) : Heure d'été (0: non, 1: oui)<br>
   **Latitude** (Double) : Latitude en degrés décimaux (N : positive, S : négative)<br>
   **Longitude** (Double) : Longitude en degrés décimaux (E : positive, O : négative)<br>
   **Altitude** (Integer) : Pas encore implémenté<br>
   **TypeSun** (TSunrise) : Type de lever/coucher: standard, civil, nautic ou astro<br>
   **Sunrise** (TDateTime) : Lever du soleil à la date sélectionnée (Sundate)<br>
   **Sunset** (TDateTime) : Coucher du soleil<br>
   **SunNoon** (TDateTime) : Soleil au zénith

### Propriétés de TMoonphases

   **Moonyear** (Integer) : Année choisie pour les phases de la lune<br>
   **Moondate** (TDateTime) : Date choisie pour la fonction isMoon<br>
   **Moondays** (TMoonDays) : Array de 56 ou 112 TMoonRecords contenant les phases de la lune pour l'année Moonyear<br>
   **MoonImages** (TImageList): Liste de 8 images de lune dans l'ordre indiqué à la valeur MType<br>
   **Crescent** (Boolean) : _True_, la liste a 8 phases et 112 dates et heures ; _False_, la liste a 4 phases et 56 dates et heures<br>
   **isMoon function** (TMoonRecord) : Retourne un Tmoonrecord s'il y a une phase au jour Moondate, sinon retourne une date invalide dans le champ MDays<br>
   **TMoonRecord**<br>
      _MDays_ (TDateTime) : date et heure de la phase de la lune Moonphase, o une date invalide (01/01/0001) si non trouvé<br>
      _MType_ (String) : En anglais : New Moon, Waxing crescent, First quarter, Waxing gibbous,
                      Full moon, Waning gibbous, third/last quarter, Waning crescent<br>
      _MIndex_ (Integer) : 0 (NM) à 7 (WC) Sert à accéder à MoonImages et/ou personnaliser l'application<br>
                 
Utilisation libre.

bb - sdtp - mai 2021   