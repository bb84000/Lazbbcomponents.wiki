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

  **Color** (TColor): Initial color<br>
  **MnuCopyCaption**, **MnuPasteCaption** (String): allow popup localization

### TCheckBoxX properties

  **CheckBoxType** : colour, square, cross, check, image.<br>
  **CheckboxColor** (Tcolor) : check square color
 
### TitlePanel properties

  **Alignment** : Title position on the box : Left, right or center<br>
  **BorderColor** (Tcolor) : Color of the box border


<h2 id="astro"> LazbbAstroComponents packet </h2>

**TSuntime** : Provides sunrise, sunset and noon times for a selected date<br>
**TMoonphases** : Provides moon phases array for a selected year

### TSuntime properties

   **Sundate** (TDateTime) : Selected day<br>
   **TimeZone** (Double) : Time offset in hours<br>
   **DST** (Double) : Daylight saving time (0: no, 1: yes)<br>
   **Latitude** (Double) : Latitude in decimal degrees (N : positive, S : negative)<br>
   **Longitude** (Double) : Longitude in decimal degrees (E : positive, W : negative)<br>
   **Altitude** (Integer) : Not yet implemented<br>
   **TypeSun** (TSunrise) : Sunrise/sunset type: standard, civil, nautic or astro<br>
   **Sunrise** (TDateTime) : Sunrise at the selected date (Sundate)<br>
   **Sunset** (TDateTime) : Sunset<br>
   **SunNoon** (TDateTime) : Noon

### TMoonphases properties

   **Moonyear** (Integer) : Selected year for moon phases<br>
   **Moondate** (TDateTime) : Selected date for the function isMoon<br>
   **Moondays** (TMoonDays) : Array of 56 or 112 TMoonRecords containing moon phases for the year Moonyear<br>
   **MoonImages** (TImageList): List of 8 moon images in the order shown on MType value<br>
   **Crescent** (Boolean) : _True_, the list has 8 phases and has 112 dates and hours ; _False_, the list has 4 phases and has 56 date and hours<br>
   **isMoon function** (TMoonRecord) : Returns a Tmoonrecord if there a moon phase on the day Moondate, else retunr an invalid datre in the MDays field<br>
   **TMoonRecord**<br>
      _MDays_ (TDateTime) : Moonphase date and hour, or InvalidDate (01/01/0001) if not found<br>
      _MType_ (String) : New Moon, Waxing crescent, First quarter, Waxing gibbous,
                      Full moon, Waning gibbous, third/last quarter, Waning crescent<br>
      _MIndex_ (Integer) : 0 (NM) to 7 (WC) Useful to acces MoonImages and/or customize application<br>
                 
Free use.

bb - sdtp - april 2021   