# LazbbAstroComponents packet<br>

[Vers page du paquet en Français](https://github.com/bb84000/Lazbbcomponents/wiki//Astre)<br>

**TSuntime** : Provides sunrise, sunset and noon times for a selected date<br>
**TMoonphases** : Provides moon phases array for a selected year
**TSeasons** : Provides seasons dates for acces selected year
**TEaster** : Provides Easter, Ascension and Pentecost dates for a selected year

### TSuntime properties

   &nbsp;&nbsp;**Sundate** (TDateTime) : Selected day<br>
   &nbsp;&nbsp;**TimeZone** (Double) : Time offset in hours<br>
   &nbsp;&nbsp;**DST** (Double) : Daylight saving time (0: no, 1: yes)<br>
   &nbsp;&nbsp; **Latitude** (Double) : Latitude in decimal degrees (N : positive, S : negative)<br>
   &nbsp;&nbsp;**Longitude** (Double) : Longitude in decimal degrees (E : positive, W : negative)<br>
   &nbsp;&nbsp;**Altitude** (Integer) : Not yet implemented<br>
   &nbsp;&nbsp;**TypeSun** (TSunrise) : Sunrise/sunset type: standard, civil, nautic or astro<br>
   &nbsp;&nbsp;**Sunrise** (TDateTime) : Sunrise at the selected date (Sundate)<br>
   &nbsp;&nbsp;**Sunset** (TDateTime) : Sunset<br>
   &nbsp;&nbsp;**SunNoon** (TDateTime) : Noon

### TMoonphases properties

   &nbsp;&nbsp;**Moonyear** (Integer) : Selected year for moon phases<br>
   &nbsp;&nbsp;**Moondate** (TDateTime) : Selected date for the function isMoon<br>
   &nbsp;&nbsp;**Moondays** (TMoonDays) : Array of 56 or 112 TMoonRecords containing moon phases for the year Moonyear<br>
   &nbsp;&nbsp;**MoonImages** (TImageList): List of 8 moon images in the order shown on MType value<br>
   &nbsp;&nbsp;**Crescent** (Boolean) : _True_, the list has 8 phases and has 112 dates and hours ; _False_, the list has 4 phases and has 56 dates and hours<br>
   &nbsp;&nbsp;**isMoon function** (TMoonRecord) : Returns a Tmoonrecord if there a moon phase on the day Moondate, else retunr an invalid date in the MDays field<br>
   &nbsp;&nbsp;**TMoonRecord**<br>
      &nbsp;&nbsp;&nbsp;&nbsp;_MDays_ (TDateTime) : Moonphase date and hour, or InvalidDate (01/01/0001) if not found<br>
      &nbsp;&nbsp;&nbsp;&nbsp;_MType_ (String) : New Moon, Waxing crescent, First quarter, Waxing gibbous,
                      Full moon, Waning gibbous, third/last quarter, Waning crescent<br>
      &nbsp;&nbsp;&nbsp;&nbsp;_MIndex_ (Integer) : 0 (NM) to 7 (WC) Useful to acces MoonImages and/or customize application<br>
	  
  
### TSeasons properties

   &nbsp;&nbsp;**Seasyear** (Integer) : Selected date for seasons<br>
   &nbsp;&nbsp;**TimeZone** (Double) : Time offset in hours<br>
   &nbsp;&nbsp;**SpringDate** (TDateTime) : Spring date<br>
   &nbsp;&nbsp;**SummerDate** (TdateTime) : Summer date<br>
   &nbsp;&nbsp;**AutumnDate** (TdateTime) : Autumn date<br>
   &nbsp;&nbsp;**WinterDate** (TDateTime) : Winter date
   
### Propriétés de TEaster

   &nbsp;&nbsp;**EasterYear** (Integer) : Selected date for Easter<br>
   &nbsp;&nbsp;**InvalidYear** (Boolean) : Return value for invalid year<br>
   &nbsp;&nbsp;**Easterdate** (TDateTime) : Easter date<br>
   &nbsp;&nbsp;**EasterMondaydate** (TDateTime): Easter monday date<br>
   &nbsp;&nbsp;**Ascensdate** (TDateTime) : Ascension datge<br>
   &nbsp;&nbsp;**Pentecdate** (TDateTime) : Pentecost date<br>
   &nbsp;&nbsp;**PentecMondaydate** (TDateTime) : Pentecost monday date
                 
Free use.

bb - sdtp - may 2021   