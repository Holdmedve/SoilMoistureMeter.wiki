## Bevezető
Felhasznált alkatrészek
* raspberry pi 2 B
* Ralink 5370 Wifi Dongle
* Jumper kábelek (Anya-Anya, Apa-Anya, Apa-Apa típusú)
* próbapanel
* YL-38 kontroller
* YL-69 szenzor
* MCP3008 A/D átalakító

A raspberry-n Raspbian Buster Lite operációs rendszer van telepítve a kis tárhelyű SD kártya miatt - 8Gb.

Cél: A szenzorral mért analóg jelet az átalakító segítségével digitális jel formájában elküldeni a raspberry pi-nak. A mért értékeket rögzíteni egy txt file-ban, valamint ezek megjelenítése grafikon formájában az idő függvényében.

A projektről egy kép:
![82529001_3009652035735354_5782159581199204352_n](https://user-images.githubusercontent.com/40375861/72483375-01877a00-3801-11ea-9bc2-3d64420ed8c0.jpg)


![j8header-2b](https://user-images.githubusercontent.com/40375861/72483592-d0f41000-3801-11ea-9513-c13ec5f9e02d.png)
![mcp3008-e1397762478714](https://user-images.githubusercontent.com/40375861/72483618-e406e000-3801-11ea-8b43-cd8b5a2d75c7.png)

A vezetékezés:
Képen látható számozás alapján - bal oldalt raspberry pin szám, jobb oldalt vezeték másik vége
- 1 - próbapanel pozitív sín
- 2 - YL-38 VCC láb
- 6 - próbapanel negatív sín
- 14 - YL-38 GND láb
- 19 - MCP 11
- 21 - MCP 12
- 23 - MCP 13
- 24 - MCP 10

a próbapanelen a következőkre van még szükség:
- pozitív sín - MCP 16
- pozitív sín - MCP 15
- negatív sín - MCP 14
- negatív sín - MCP 9

valamint

- MCP 8 - YL-38 A0

Végül az YL-38 két szabadon maradt lábát a szenzor két lábával

- A putty val ssh-en keresztül össze lehet kapcsolni a raspberryt és a pc-t. Az SSH engedélyezve lett a raspberry-n. https://www.raspberrypi.org/documentation/remote-access/ssh/. Előfordult olyan probléma hogy, puttyval nem sikerült a csatlakozás, “host not found” hibaüzenetet dobott, pedig nem változtattam meg a hostname-t a raspberry-n. A megoldás ez a video volt: https://www.youtube.com/watch?v=GrDi2aDTwFM. Előfordulhat hogy a vírsuirtó felülírja a hosts file-t a system 32-ben és kikommentel mindent. Ezt a funkciót ki lehet kapcsolni de biztonsági okokból nem ajánlott.
- A grafikon megjelenítése azután lehetséges volt, hogy engedélyeztem az X11 forwarding funckiót a raspberry-n. Ehhez ki kellett venni a komment jelet a `/etc/ssh/ssh_config` file ban a `#X11Forwarding yes` sorban.

## A mérésről
* https://learn.adafruit.com/raspberry-pi-analog-to-digital-converters/mcp3008
Az A/D konverterhez szükség volt a nevű adafruit-mcp3008 python modulra.
### soil.py
* Ez a python script végzi a mérések rögzítését egy txt fileba. A 22. sorban `i = str(mcp.read_adc(7))` a hetes abból fakad, hogy a szenzor a konverter 7-es csatornájára van rácsatolva. Az új méréseket hozzáfűzi az előzőekhez, nem bántja a korábbiakat. A méréseket dátummal együtt menti el `dátum,érték` formában. Az időből a `[:19]` segítségével le lehet vágni a percnél kisebb mértékegységeket. A program addig fut ameddig a felhasználó egy Ctrl+C lenyomásával le nem állítja.
https://keyboardinterrupt.org/catching-a-keyboardinterrupt-signal/  A billentyűlenyomást exception-ként elkapja és bezárja a megnyitotta file-t mielőtt kilép. A mérés intervalluma az `Intervall` változóban módosítható.
### show_graph.py
![Untitled](https://user-images.githubusercontent.com/40375861/72486706-fc7bf800-380b-11ea-8ce5-465cf721139b.png)
* Ez a program végzi a grafikon kirajzolását. A txt fileból kiolvassa az adatokat, listában tárolja őket, külön a 2 tengelyre. Néha ismeretlen okokból a semmit rögzített, '' ez került a txt-be ezért van szükség a `pop(-1)` re, hogy az utolsó tagot törölje. Ahhoz, hogy a metplotlib dátumokat legyen képes az x tengelyre felvenni, stringngekből datetime objektumokat készít a program. https://stackoverflow.com/questions/23644020/matplotlib-string-to-dates

### clear_data.py
* megnyitja írásra a txt-t ezzel törölve mindent, ami eddig benne volt.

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
