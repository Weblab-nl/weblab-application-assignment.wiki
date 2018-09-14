# Sollicitatieopdracht Weblab.nl

Onder meer door de grote hoeveelheid goede artikelen op de website komen er dagelijks veel bezoekers naar de www.theperfectwedding.nl.
Naast goede tekstuele inhoud heeft een goed artikel ook goed beeld nodig. Veel van het beeld dat gebruikt wordt, wordt aangeleverd door trouwfotografen. Tussen deze, ondertussen erg grote collectie van foto’s, zit niet in alle gevallen geschikt beeld voor een artikel. Om dan toch geschikt beeld te kunnen gebruiken, worden er afbeeldingen van het internet gebruikt.
Wanneer iemand van de redactie nu een afbeelding van het internet gebruikt, downloadt diegene de afbeelding eerst naar zijn computer, om de afbeelding vervolgens weer te uploaden in het CMS, waarna de afbeelding gebruikt kan worden in een artikel.

Om het uploaden van afbeeldingen te versimpelen is er ooit een kleine “helper class” geschreven. Deze klasse is verantwoordelijk voor de validatie van een geüpload bestand, het verplaatsen van het bestand naar de juiste locatie en tot slot zorgt de klasse ook nog voor een stukje foutafhandeling als dit nodig is.

Een klein stukje voorbeeldcode, van de “uploader helper class” in gebruik, ziet er als volgt uit:

![](https://raw.githubusercontent.com/Weblab-nl/weblab-application-assignment/master/Example/images/uploadExample.png)

In het geval van www.theperfectwedding.nl wordt bij het aanroepen van de saveMediaFile(array $data) methode van de \MediaModel klasse de afbeelding ook nog omgezet naar de juiste afbeeldingsformaten. De verschillende afbeeldingsformaten die op dit moment gebruikt worden zijn: 320, 640, 960 en 2048 pixels breed. De variant met een breedte van 2048 pixels wordt alleen aangemaakt als het bronbestand ook minimaal een breedte van 2048 pixels heeft. Verder worden er ook nog thumbnails gemaakt in de verhoudingen: 100x100, 140x140, 200x200, 400x400 en 600x600 pixels.
Na het aanmaken van de afbeeldingen in de verschillende verhoudingen, wordt de afbeelding aan de database toegevoegd.

Het zoeken naar een afbeelding op het internet om in te voegen in een artikel, deze afbeelding te downloaden naar de lokale computer, om vervolgens de afbeelding weer te uploaden naar de webserver, kost de redactie veel tijd. Het zou daarom fijn zijn, als de redactie, afbeeldingen rechtstreeks zou kunnen downloaden via de browser naar de webserver. Dit zou bijvoorbeeld kunnen met het volgende voorbeeldformulier:

![](https://raw.githubusercontent.com/Weblab-nl/weblab-application-assignment/master/Example/images/downloadFormExample.png)

## Opdracht:
Implementeer de eerder beschreven gewenste downloadfunctionaliteit, zodat de redactie de afbeeldingen die ze online vindt, snel kan toevoegen aan het CMS.
Gebruik bij het maken je implementatie geen extern PHP-framework. Het is wel toegestaan om bijvoorbeeld bij het opmaken van de gebruikersinterface Twitter Bootstrap te gebruiken.
De in het codevoorbeeld gebruikte FileUploader klasse is bij de opdracht gevoegd, het zou fijn zijn als je bij de implementatie van de downloadfunctionaliteit een zelfde soort interface heeft als de FileUploader klasse. Misschien dat overerving van klassen je hier kan helpen.
Waar nodig kan je natuurlijk de FileUploader klasse herschrijven. Hetzelfde geldt voor de bijgevoegde UploadException en ImageResizer klassen.

### Bijgevoegd:
- readme.doc
- uploaderExample.php
- FileUploader.php
- UploadException.php
- ImageResizer.php
- media.sql (database dump van de media tabel)

We zullen je eindresultaat uiteindelijk beoordelen op “code conventions”, gebruik van commentaar, foutafhandeling,  code veiligheid, gebruik van OOP en efficiëntie van de code.

Succes!





