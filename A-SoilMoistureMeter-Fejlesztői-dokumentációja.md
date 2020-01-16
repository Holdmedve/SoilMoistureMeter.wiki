## Bevezető
Felhasznált alkatrészek
* Ralink 5370 Wifi Dongle
* Jumper kábelek (Anya-Anya, Apa-Anya, Apa-Apa típusú)
* próbapanel
* YL-38 kontroller
* YL-69 szenzor
* MCP3008 A/D átalakító

Cél: A szenzorral mért analóg jelet az átalakító segítségével digitális jel formájában elküldeni a raspberry pi-nak. A mért értékeket rögzíteni egy txt file-ban, valamint ezek megjelenítése grafikon formájában az idő függvényében.

A projektről egy kép:
![82529001_3009652035735354_5782159581199204352_n](https://user-images.githubusercontent.com/40375861/72483375-01877a00-3801-11ea-9bc2-3d64420ed8c0.jpg)


## Email küldés phytonban
* Az e-mail küldése egyszerűen megvalósítható python nyelven miután importáljuk a 
 ‘smtplib’ és az ‘ssl’ könyvtárakat a következő képpen `import smtplib, ssl`. Az importálás után szükség van természetesen egy e-mail szolgáltatónál létrehozott felhasználóhoz való hozzáférésre (e-mail cím,jelszó), valamint a szerver DNS címére és portjára ahol komunikálhatunk. Erről információt itt találtam: https://realpython.com/python-send-email/.
 Én egy ‘gmail’ fiókot használtam e-mail küldésre. Néhány szolgáltató alapértelmezetten, biztonsági okokból, nem engedélyezi hogy külső, ‘idegen’ alkalmazásból küldjenek e-mailt. Ez problémát jelentett, de a következő youtube videó útmutatásként szolgált: https://www.youtube.com/watch?v=JRCJ6RtE3xU.
 Gmail esetében meg kell keresni az ugynevezett ‘lesssecureapps’(=Kevésbé biztonságos alkalmazások hozzáférése) menüt ahol az alapértelmezés átkapcsolható engedélyezettre.
![Képkivágás](https://user-images.githubusercontent.com/45069028/72477733-7dc59180-37f0-11ea-9c6d-72263c9d106a.PNG)
* Igényesebb levél:
 Ahhoz hogy igényesebb levelet küldhessünk, amibe esetleg hivatkozás, kép stb. is kerülhet, már plusz modulra is szükség lehet. Én “MIME messages”-t használtam amihez az email.mime -ra van szükség   (`from email.mime.text import MIMEText`). ”MIME message” segítségével html nyelven formázhatjuk az üzenetünket `<html>` `</html>` tag-ek között. Ennek használatához, a fentiekben már említett oldalon (https://realpython.com/python-send-email/), szintén megtalálható a kellő imertető.
* Kép beszúrása:
 Kép beszúrásához a következő oldal található hasznos útmutatás: https://stackoverflow.com/questions/13070038/attachment-image-to-send-by-mail-using-python?fbclid=IwAR2UgmC-O1in5ZLfcc21-AqXsdTsfLnh09sOmLOMbiAUEvXoPqylswysz00. A kép beszúrásakor szükséges volt következő könyvtár importálására is: ‘os’ a következő képpen `import os`. Fontos, hogy a kép, a python fájllal egy mappába kerüljön. Illetve az említett oldalon található megoldás nem minden képformátumot ismer fel. Felismeri például .png képeket, de nem működik például .ico fájl esetén.
