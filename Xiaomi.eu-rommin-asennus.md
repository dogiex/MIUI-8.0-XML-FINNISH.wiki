# Tässä ohjeet xiaomi.eu rommin asentamista varten
### kuvat ei toimi tällä hetkellä, korjataan pikimmiten

## 1. Tee Xiaomi tili
Nykyään Xiaomi lukitsee kaikkien uusien laitteidensa bootloaderin, eli et voi asentaa laitteelle custom rommia (esim. xiaomi.eu rommia) ilman, että avaat tämän lukituksen. Jotta voit avata lukituksen sinulla täytyy ensin olla xiaomille tili (Mi Account). Luo siis tili ensin osoitteessa [en.miui.com](http://en.miui.com).

## 2. Täytä tilisi turvallisuustiedot
Kirjaudu xiaomin foorumeille ja täytä tilisi puuttuvat turvallisuustiedot.

## 3. Pyydä lukituksen poistoa (bootloader unlock request)
Mene sivustolle [http://en.miui.com/unlock/](http://en.miui.com/unlock/) ja pyydä tilillesi lukituksen poistoa. Huomaa, että tämä pyyntö on tilikohtainen, ei laitekohtainen, eli tämän sinun täytyy tehdä vain kerran per käyttäjätili. Kun olet tämän tehnyt, ei sinun tarvitse tätä tehdä enää ikinä.
![Pyydä lukituksen poistoa](https://a.uguu.se/BQwJgl3dUK75_chrome_2017-06-11_17-08-36.png)  
Kun pyydät lukituksen poistoa, ole rehellinen ja kerro miksi haluat poistaa lukituksen. Valehtelu tai copy+paste toiselta keskustelufoorumilta ei ole hyvä juttu ja pahimmassa tapauksessa Xiaomi saattaa jopa hylätä hakemuksesi.

Hakemuksen käsittely saattaa kestää muutamasta minuutista jopa useaan päivään, joten älä saa sydänkohtausta, jos et saa mitään vastausta heiltä heti. Saat ensin kuitenkin vahvistusviestin tästä, jonka jälkeen seuraava viesti pitäisi olla joko hyväksyminen tai hylkääminen. Kun olet saanut hyväksynnän, voit huokaista helpotuksesta, sillä tätä kohtaa ei tarvitse enää käyttäjätililläsi tehdä.

## 4. Asenna uusin MIUI versio laitteellesi
[Siirry](http://en.miui.com/download.html) seuraavaksi lataamaan uusin versio MIUI:sta.  
Valitse sivuilta ensin laitteesi malli ja sen jälkeen "Flashing Guide" ja sitten "Fastboot Update":  
![Flashing guide](https://a.uguu.se/Mhnqic0GKm1y_chrome_2017-06-11_17-18-09.png)  
![Fastboot Update](https://a.uguu.se/twucclNVBfFl_chrome_2017-06-11_17-20-40.png)

Lataa [MiFlashTool](http://api.en.miui.com/url/MiFlashTool) koneellesi ja asenna se.  
![Lataa MiFlashTool](https://goo.gl/pS3rm9)

Selaa listalta oma laitteesi (tässä esimerkissä siis Mi3) ja lataa tiedosto.
![Fastboot Mi3 China Developer version link](https://goo.gl/qePpaO)  
Suosittelen lataamaan China Developer Version, koska sillä lukituksen poisto toimii varmemmin. Global versiolla (developer tai stable) tämä nykyään toimii myös, joten päätös on sinun.

Seuraa sivulla olevia muita ohjeita ja suorita asennus loppuun.

## 5. Avaa bootloader
1. Kirjaudu laitteellasi Mi Accounttiin, jossa haluat avata bootloaderin
2. Mene puhelimen asetuksissa seuraavaan polkuun: Settings > About phone, ota kehittäjäasetukset käyttöön napauttamalla 'MIUI version' kohtaa monta kertaa. Tämän jälkeen mene Settings > Additional settings > Developer options > Mi Unlock status, ja lisää Mi Accounttisi ja laitteesi.
3. Lataa, asenna ja käynnistä unlocker ohjelma PC-tietokoneellasi [täältä](http://en.miui.com/unlock/download_en.html). Kirjaudu sisään Mi Accountillasi ohjelmassa.
4. Käynnistä laitteesi fastboot-tilaan pitämällä Virtapainiketta ja Äänenvoimakkuus- painiketta pohjassa kunnes Mi-logo ilmestyy näytölle. Päästä Virtapainike irti, mutta pidä vielä Äänenvoimakkuus- painiketta pohjassa, kunnes olet fastboot-tilassa. Tämän jälkeen yhdistä laite tietokoneeseesi.
5. Seuraa unlocker ohjelmassa ilmestyviä ohjeita ja avaa laitteesi bootloader.
6. Valmista tuli!
7. Jos ohjelma kertoo, "binding time is too short", kun yrität avata lukitusta, [kokeile vanhempaa Mi Unlock ohjelmaa](https://drive.google.com/open?id=0B9wtW2KGOf0RYWhLNG9ybWM3OG8).
8. Käynnistä laite uudelleen.  
[Lähde](https://www.reddit.com/r/Xiaomi/wiki/advanced/bootloader)

## 6. Asenna ADB, Fastboot ja Ajurit
Seuraa [tässä sivustolla](https://forum.xda-developers.com/showthread.php?t=2588979) olevia ohjeita.

## 7. Asenna TWRP Recovery ja Xiaomi.eu rom
1. Lataa tietokoneellesi official TWRP Recovery osoitteesta [https://twrp.me/](https://twrp.me/).  
![Cancro TWRP Recovery download](https://goo.gl/m4rxW1)
2. Mene takaisin laitteesi asetuksiin: Settings > Additional settings > Developer options ja ota USB-vianetsintä (USB-debug) käyttöön.
3. Jos laitteesi kysyy sallitaanko USB-debugging, valitse "OK".
4. Ota Fastboot-mode ja/tai OEM-unlock käyttöön, mikäli on.
5. Avaa tietokoneeltasi se kansio, johon tallensit twrp recovery tiedoston ja nimeä tiedosto uudelleen "twrp.img", jotta se on helpompi kirjoittaa.
6. Klikkaa tyhjää kohtaa kansiossa ja paina SHIFT+ hiiren oikea painike, jotta tulee valikko esiin jossa lukee avaa komentokehoite tähän (esimerkissä käytetään PowerShelliä).  
![Valikko](https://goo.gl/Jtobpn)
7. Testaa yhteyttä laitteellesi antamalla komento: adb devices  
![adb devices](https://goo.gl/DXD8oe)
8. Mikäli se näyttää yllä mainitulta kuvalta, tietokoneesi tunnistaa laitteen ja voit jatkaa eteenpäin.
9. Käynnistä laite takaisin fastboot tilaan jo mainittujen ohjeiden mukaisesti tai antamalla komento: adb reboot bootloader, jos laite vain käynnistyy uudelleen, käynnistä laite uudelleen fastboot-tilaan manuaalisesti.
10. Anna komentokehotteessa komento: fastboot devices  
![Fastboot devices](https://goo.gl/URDb3N)
11. Jos komentokehote ilmoittaa ylläolevan kuvan mukaan, voit jatkaa.
12. Asenna TWRP laitteelle antamalla komento: fastboot flash recovery twrp.img  
![flash twrp](https://goo.gl/Kex0p8)
13. Tämän jälkeen sinun täytyy käynnistää suoraan twrp recoveryyn kulkematta käyttöjärjestelmän kautta, muuten MIUI:n oma recovery korvaa TWRP recoveryn. Käynnistä laite recoveryyn painamalla Äänenvoimakkuus+ painiketta ja Virtapainiketta samanaikaisesti niin kauan, kuin näet Mi-logon ilmestyvän ruudulle ja sen jälkeen päästä irti Virtapainikkeesta, mutta paina vielä Äänenvoimakkuus+ painiketta niin kauan, kun TWRP recovery ilmestyy.
14. Jos TWRP recovery kysyy system modificationista jotain, valitse valintaruutu, "do not show this again" ja pyyhkäise "Swipe for modifications".
15. Muista ottaa varmuuskopio (Backup) koko laitteestasi ja siirrä se tietokoneellesi, mikäli tälle on tarve (huom. laitteesi tiedostot katoaa sisäiseltä tallennustilalta).
16. Mene Wipe valikkoon ja sieltä Format Data, kirjoita "yes", jolloin kaikki sisäinen tallennustilasi formatoituu eli poistetaan. Menetät siis kaikki tiedot, mitä laitteen sisäisellä tallennustilalla on. Tämä ei poista sd-kortillasi olevia tiedostoja. Paina näytöllä olevaa kotipainiketta ja valitse "Reboot" ja "Recovery". Laite täytyy käynnistää uudelleen recovery tilaan. Mikäli tämä painike ei toiminut, tee se käsin käyttäen Äänenvoimakkuus+ ja Virtapainikkeita.
17. Tässä vaiheessa viimeistään recoveryn pitäisi kysyä "Keep System Read only?", valitse "Never show this screen during boot again" ja pyyhkäise "Swipe to Allow Modifications".
18. Lataa ja siirrä lataamasi [Xiaomi.eu rom](https://xiaomi.eu/community/link-forums/rom-downloads.73/) laitteeseesi. Omassa tietokoneessa / Resurssienhallinnassa sinulla pitäisi näkyä laitteesi vaikka se on TWRP recoveryssä, sillä se tukee tiedostojen lähettämistä.  
![xiaomi.eu rom](https://goo.gl/mjK4IL)
19. Valitse TWRP Recoveryssä "Install" ja selaa sieltä 'sdcard' kansio, jossa tiedoston pitäisi olla. Klikkaa tiedostoa ja pyyhkäise sen jälkeen "Swipe to confirm Flash".
20. Odota, kunnes asennus loppuu ja valitse "Wipe cache/dalvik" > "Swipe to Wipe" > "Reboot System".
21. Valitse haluatko asentaa TWRP sovelluksen laitteellesi ja asennetaanko se järjestelmäsovelluksena, itse otan nämä valinnat pois ja valitse "Do not install" ja sen jälkeen "Reboot".
22. Odota, että laite käynnistyy käyttöjärjestelmään. Tässä saattaa kestää jopa 20 minuuttia, joten ole kärsivällinen.
23. Se on siinä! 😄 

## 8. Käyttöjärjestelmän päivittäminen
Lataat vain uuden version Xiaomi.eu sivustolta ja siirrät sen laitteellesi. Avaat Päivittäjä-sovelluksen ja sovelluksen valikosta (oikea yläkulma) valitse päivityspaketti ja valitse lataamasi tiedosto ja asennus scripti hoitaa loput. Jos jostain syystä laite vain käynnistyy uudelleen käyttöjärjestelmään tai pelkästään TWRP recoveryyn eikä asennusta suoriteta automaattisesti, voit tehdä sen manuaalisesti noudattamalla yllämainittujen ohjeiden kohtien 18.-20. mukaisesti.

