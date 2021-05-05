# Lazarus Components 

[Vers page d'accueil en Français](https://github.com/bb84000/Lazbbcomponents/wiki/Accueil)<br>
[Goto LazbbAstroComponents](#astro)

## LazbbComponents packet<br>

Extra components with properties unavailable in Lazarus/FPC native components

**TSCrollButton** : Text scrolling button (TSpeedbutton descendant)<br>
**TSCrollLabel** : Text scrolling label (TLabel descendant)<br>
**TColorPicker** : Colors choice similar to Components inspector (Colors combo box plus colors dialog button)<br>
**TCheckBoxX** : Multifunction check box: colored square, cross, check mark, image.
**TitlePanel** : Panel with a title like a GroupBox. Can change border color and title alignment

### TSCrollButton and TScrollLabel properties

  **Scrolling** (True or false): Enable or disable caption scrolling. When caption is
            shorter than button width, scrolling is always disabled. Default: 
			scrolling  is not enabled.<br>
  **ScrollInterval** (ms): Set the scroolling speed. A low interval means a high
            scrolling speed. A too low value doesn(t allow a smooth scrolling as 
			the processor cannot do its job in the interval. Default : 50 ms.<br>
  **ScrollAutoString** (string): String added at teh end of the text during scrolling.
            Default is '...'<br> 
  **ScrollGraph** (True or false): Enable graphic (smooth) scrolling (pixel by pixel 
            instead text scrolling (character by character). Default: graphic.<br>
  **ScrollStep** (number): Scrolling step (character or pixel according scrolling 
            mode). Default 1<br>
  **ScrollDirection** : Scrolling direction, left to right or right to left.
            Default : left to right.

### TcolorPicker properties

  Base colors, and their identifiers cannot be changed.<br>
  Selected text cannot be edited. To change the selected color, use the colors dialog
  or paste a color with the popup menu. An invalid color is ignored.<br>
  Selected colours not in base colours are added at the end of the list.<br>
  Like base combo box, component height is related to the items height.<br>
  The colors dialog is localized by the operating system.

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
   **Crescent** (Boolean) : _True_, the list has 8 phases and has 112 dates and hours ; _False_, the list has 4 phases and has 56 dates and hours<br>
   **isMoon function** (TMoonRecord) : Returns a Tmoonrecord if there a moon phase on the day Moondate, else retunr an invalid date in the MDays field<br>
   **TMoonRecord**<br>
      _MDays_ (TDateTime) : Moonphase date and hour, or InvalidDate (01/01/0001) if not found<br>
      _MType_ (String) : New Moon, Waxing crescent, First quarter, Waxing gibbous,
                      Full moon, Waning gibbous, third/last quarter, Waning crescent<br>
      _MIndex_ (Integer) : 0 (NM) to 7 (WC) Useful to acces MoonImages and/or customize application<br>
                 
Free use.

bb - sdtp - april 2021   