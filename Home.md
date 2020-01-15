# A SoilMoistureMeter Felhasználói dokumentációja

# A SoilMoistureMeter Fejlesztői dokumentációja

## Email küldés phytonban
* Az e-mail küldése egyszerűen megvalósítható python nyelven miután importáljuk a 
 ‘smtplib’ és az ‘ssl’ könyvtárakat a következő képpen `import smtplib, ssl`. Az importálás után szükség van természetesen egy e-mail szolgáltatónál létrehozott felhasználóhoz való hozzáférésre (e-mail cím,jelszó), valamint a szerver DNS címére és portjára ahol komunikálhatunk. Erről információt itt találtam: https://realpython.com/python-send-email/.
 Én egy ‘gmail’ fiókot használtam e-mail küldésre. Néhány szolgáltató alapértelmezetten, biztonsági okokból, nem engedélyezi hogy külső, ‘idegen’ alkalmazásból küldjenek e-mailt. Ez problémát jelentett, de a következő youtube videó útmutatásként szolgált: https://www.youtube.com/watch?v=JRCJ6RtE3xU.
 Gmail esetében meg kell keresni az ugynevezett ‘lesssecureapps’(=Kevésbé biztonságos alkalmazások hozzáférése) menüt ahol az alapértelmezés átkapcsolható engedélyezettre.
![](https://www.google.com/url?sa=i&source=images&cd=&ved=2ahUKEwiaqv-v0IbnAhUGKewKHS7-Bm4QjRx6BAgBEAQ&url=https%3A%2F%2Fdevanswers.co%2Fallow-less-secure-apps-access-gmail-account%2F&psig=AOvVaw1AY8eBAX7gD4z9YRRrNJte&ust=1579212822204479)
* Igényesebb levél:
 Ahhoz hogy igényesebb levelet küldhessünk, amibe esetleg hivatkozás, kép stb. is kerülhet, már plusz modulra is szükség lehet. Én “MIME messages”-t használtam amihez az email.mime -ra van szükség   (`from email.mime.text import MIMEText`). ”MIME message” segítségével html nyelven formázhatjuk az üzenetünket. Ennek használatához, a fentiekben már említett oldalon (https://realpython.com/python-send-email/), szintén megtalálható a kellő imertető.
* Kép beszúrása:
 Kép beszúrásához a következő oldal található hasznos útmutatás: https://stackoverflow.com/questions/13070038/attachment-image-to-send-by-mail-using-python?fbclid=IwAR2UgmC-O1in5ZLfcc21-AqXsdTsfLnh09sOmLOMbiAUEvXoPqylswysz00
 A kép beszúrásakor szükséges volt következő könyvtár importálására is: ‘os’. Fontos, hogy a kép, a python fájllal egy mappába kerüljön. Illetve az említett oldalon található megoldás nem minden képformátumot ismer fel. Felismeri például .png képeket, de nem működik például .ico fájl esetén.
