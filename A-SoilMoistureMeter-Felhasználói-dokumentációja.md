## Beüzemelés lépései
A lépéseket csak egyszer szükséges végrehajtani. Ha bármelyik lépésnél elakad értesítsen minket a soilmoist@gmail.com címen és a nap 24 órájában segítünk Önnek.
1. Szerezzen egy HDMI kábelt, billentyűzetet, valamint egy monitort/tv-t. Helyezze a billentyűzet vezetékének végződését a raspberry pi USB nyílásába. Helyezze a HDMI egyik végét a raspberry megfelelő nyílásába, másik végét a tv/monitorba. Helyezze a raspberry py-hoz tartozó adaptert a falba, a másik végződését pedig a raspberry pi megfelelő nyílásába. Legfeljebb egy percen belül egy fekete hátterű szöveges felület fogadja Önt.
2. A következő lépés a felhasználónév és jelszó megadása: gépelje be `pi`, majd nyomjon entert. Gépelje be `raspberry`, majd nyomjon entert.
3. Ez a lépés a wifire csatlakozásról szól. Gépelje be a következőt idézőjelek nélkül `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`. A következő fogadja:
```
network={
    ssid="wifi neve"\n
    psk="jelszó"
}
```
A `wifi neve` helyére írja be az otthoni wifi hálózat nevét, a `jelszó` helyére a hálózat jelszavát. Fontos hogy az idézőjelek mindkét sorban megmaradjanak! Ezt követően nyomja le a Ctrl+O billentyűket, enter, majd Ctrl+X. Ha ezzel megvan gépelje be `sudo reboot now`. Ezzel újraindítja a raspberry-t.
4. Gépelje be `cd SoilMoistureMeter/code` üssön entert, majd gépelje be `sudo nano emil_phy.py`. A következő 3 sor lesz a fontos: 
``` 
sender_email = "emailcim"
    receiver_email = "emailcim"
    password = "jelszo"
``` 
Az `emailcim` ek helyére gépelje be az email címét, a `jelszo` helyére pedig az email-éhez tartozó jelszót. Üssön Ctrl+O majd Enter, végül CTRL+X-et.

5. Helyezze a kétlábú szenzort a növény földjébe olymódon, hogy ne látszódjanak a lábak.

### Gratulálok ön végigcsinálta a beüzemelést

# Használati útmutató
Amennyiben számítógépéről szeretne aktuális képet kapni a talajnedvesség mértékéről, kérem előbb hajtsa végre a "Hozzáférés személyi számítógépről" szekciót, majd térjen vissza erre a pontra.
1. gépelje be hogy `cd SoilMoistureMeter/code`. 
2. A mérés elindításához `python soil.py` majd enter
3. Amennyiben kíváncsi grafikon formájában megtekinteni ez eddigi valamint az aktuális nedvességtartalmat üssön Ctrl+C -t majd gépelje be hogy `python3 show_graph.py`. Ez megjeleníti a grafikont egy külön ablakban. A mérés folytatásához zárja be az ablakot és lépjen vissza a 2. lépésre

Amennyiben az eddig mért adatokat törölni szeretné gépelje be hogy `python3 clear_data.py`


# Hozzáférés személyi számítógépről
A következő programokra lesz szüksége: Xming, Putty. Az alábbi linkeken letöltheti az említett programokat.
- https://sourceforge.net/projects/xming/
Download gomb megnyomása utána futtassa az exe-t. Az útvonalát, ahová elmentette ezt a filet-t, jegyezze föl, mégszükség lesz rá.
- https://www.putty.org/
kattintson a "here" kék szövegre, hogy megkezdje a letöltést. Indítsa el a programot, majd bal oldalon keresse meg a következő menü pontot: Connection->SSH->X11. Pipálja ki az 'Enable X11 Forwarding'-t. Az 'X display location' rublikába 'localhost:0'. A 'X authority file for local display' rublikába írja bele az Xming.exe korábban feljegyzett útvonalát.
Ezt követően lépjen vissza az SSH menupontba. A 'connection type' alatt jelölje be az SSH lehetőséget. 'HostName' rublikába írja be hogy raspberrypi, a port helyére írjon 22-t. Írjon be egy önnek tetsző nevet a Saved Sessions rublikába majd nyomja meg a Load gombot. Következő alkalommal csak válassza ki ezt a nevet és kattintson a load gombra.
Alul kattintson az open gombra. A felugró ablakban nyomja meg a Yes gombot. Most visszatérhet a Használati Útmutatóhoz.
