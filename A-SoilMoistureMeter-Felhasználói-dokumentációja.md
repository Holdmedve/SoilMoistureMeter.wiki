## Beüzemelés lépései
1. Szerezzen egy HDMI kábelt, billentyűzetet, valamint egy monitort/tv-t. Helyezze a billentyűzet vezetékének végződését a raspberry pi USB nyílásába. Helyezze a HDMI egyik végét a raspberry megfelelő nyílásába, másik végét a tv/monitorba. Helyezze a raspberry py-hoz tartozó adaptert a falba, a másik végződését pedig a raspberry pi megfelelő nyílásába. Legfeljebb egy percen belül egy fekete hátterű szöveges felület fogadja Önt.
2. A következő lépés a felhasználónév és jelszó megadása: gépelje be idézőjelek nélkül "pi", majd nyomjon entert. Gépelje be szintén ékezetek nélkül "raspberry", majd nyomjon entert.
3. Ez a lépés a wifire csatlakozásról szól. Gépelje be a következőt idézőjelek nélkül "sudo nano /etc/wpa_supplicant/wpa_supplicant.conf". A következő fogadja:
`network={
    ssid="testing"
    psk="testingPassword"
}`