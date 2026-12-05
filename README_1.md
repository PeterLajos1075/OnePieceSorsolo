# One Piece sorsoló – telefonos útmutató

## Mi van a csomagban

- **index.html** – a sorsoló. **Ez csak a Macen van**, nem kerül fel az internetre, így más nem tudja használni.
- **telefon.html** – a játékosok telefonos oldala. **Csak ez kerül fel a GitHubra.** Önmagában használhatatlan: aki a sorsoló nélkül megnyitja, csak annyit lát, hogy „Ehhez az oldalhoz a szervezőtől kapott link kell”.
- **README.md** – ez az útmutató. Ezt sem kell feltölteni.

A 2 vs 2 mód pontosan úgy működik, mint eddig.

## 1. Előkészítés (egyszer kell)

### A telefonos oldal feltöltése GitHub Pages-re

1. Jelentkezz be a github.com oldalon (ingyenes fiók kell hozzá).
2. Jobb felül a **+** gombbal hozz létre egy **New repository**-t. Adj neki semmitmondó nevet, ami nem árulja el, mire való. Legyen **Public** (ingyenes fióknál a GitHub Pages csak így működik, és mivel csak a telefonos oldal kerül fel, ez nem gond). Kattints a **Create repository** gombra.
3. A repó oldalán kattints az **uploading an existing file** linkre (vagy **Add file → Upload files**), húzd be **csak a telefon.html** fájlt, majd kattints a **Commit changes** gombra.
4. Menj a **Settings → Pages** menübe. A **Source** legyen **Deploy from a branch**, a branch **main**, a mappa **/ (root)**. Kattints a **Save** gombra.
5. 1–2 perc múlva megjelenik a cím, valahogy így: `https://felhasznalonev.github.io/reponev/`. A telefonos oldal címe ennek a végére írt **telefon.html**, vagyis: `https://felhasznalonev.github.io/reponev/telefon.html`. Ezt jegyezd fel.

### A sorsoló a Macen

1. Tedd az **index.html** fájlt egy állandó helyre, például a Dokumentumok mappába egy „Sorsoló” mappába. Ne nevezd át, és ne mozgasd később.
2. Nyisd meg **Chrome-ban**: jobb klikk a fájlon → **Megnyitás ezzel** → **Google Chrome**. Mindig Chrome-ból nyisd meg, mert az adatokat a böngésző tárolja. Érdemes könyvjelzőt tenni rá.
3. Első megnyitáskor a **Telefonos bejelentkezés** dobozban a **Haladó** rész magától lenyílik. A címmezőbe másold be a telefonos oldal címét (a fenti 5. lépésből), majd kattints mellé. Ezután a dobozban megjelenik a játékosoknak szóló link.
4. Csinálj az index.html-ről egy **biztonsági másolatot** (pendrive vagy felhő), mert csak a Macen van meg.

## 2. A verseny napján

1. Nyisd meg a sorsolót Chrome-ban. Ha kell, kattints az **Új verseny** gombra. 1 vs 1 mód legyen kiválasztva.
2. Fent, a **Telefonos bejelentkezés** dobozban van a link. Kattints a **Másolás** gombra, és küldd el a csoportchatbe. A doboz tetején zöld pöttyel ott kell lennie, hogy **Kapcsolódva**.
3. A játékosok megnyitják a linket, beírják a nevüket, és megnyomják a **Bejelentkezem** gombot. A nevük magától bekerül a névsorba, mellette egy 📱 jel. A ★ azt jelenti, hogy az illető felajánlotta a telefonját asztali telefonnak.
   - Kérd meg őket, hogy a linket **Safariban vagy Chrome-ban** nyissák meg, ne a Messenger saját beépített böngészőjében, mert az elfelejtheti a bejelentkezést.
   - Amit beírnak, az lesz a nevük, kitalált név is lehet. Ha valaki elírta, a telefonján rányom a **Kijelentkezés** gombra, és újra beírja. A sorsolóban a rossz név magától eltűnik.
   - Nevet kézzel is beírhatsz, ha valakinek nincs telefonja.
4. Ha megvan mindenki, kattints a **Rendben, indulhat a sorsolás** gombra.
5. Minden asztalnál válaszd ki, kinek a telefonjára menjen a párosítás (📱 név), vagy azt, hogy **Kézi** (ennél az asztalnál nem lesz telefon, a győztest te jelölöd). Amíg valamelyik asztalnál nincs választás, a kiküldés gomb nem nyomható meg, és kiírja, melyik asztal hiányzik.
6. Kattints a **Párosítás kiküldése** gombra. A kiválasztott telefonokon megjelenik az asztal és a pár, a szabadnapos telefonján pedig az, hogy **Ebben a fordulóban pihensz**. A többiek a párjuktól vagy tőled tudják meg, hol játszanak.
7. Az asztal közepén lévő telefonon megnyomják a **Start** gombot. A sorsolóban annál az asztalnál elindul az óra.
8. A meccs végén a telefonon rányomnak a győztes nevére, és megerősítik. A sorsolóban magától bejelölődik a győztes és az időbónusz.
9. Ha minden asztal megvan, kattints a **Pontok kiadása, következő forduló sorsolása** gombra, és kezdd újra az 5. lépéstől.

## Az időbónusz

- 30 perc játékidő + 5 perc ráadás. Ezt, és a bónusz plafonját (20 perc) a Telefonos bejelentkezés dobozban állíthatod.
- A győztes a játékidőből hátralévő egész perceket kapja, legfeljebb 20-at: ha 20 perc maradt, 20-at, ha 15, 15-öt, ha 10, 10-et. Ha a ráadásban dől el a meccs, 0-t.
- A hivatalos időt a sorsoló számolja: a Start és az eredmény ntfy-szerveren mért idejéből, nem abból, hogy mikor ért oda az üzenet. Ezért akkor is pontos, ha a Mac közben le volt zárva.
- A bónuszt a **−** és **+** gombbal mindig javíthatod.

## Ha valami nem úgy megy

- **Lemerült vagy otthon maradt a kiválasztott telefon:** az asztalnál kattints a másik játékos 📱 gombjára, majd a **Küldés** gombra.
- **A telefonon ez áll: „Nem sikerült elküldeni – szólj a szervezőnek”:** a telefonon látszik a győztes és a bónusz. Kattints a győztes nevére a sorsolóban, és állítsd be a bónuszt. A telefon szándékosan nem próbálkozik újra, hogy ne menjen felesleges üzenet.
- **„Nem jött Start-üzenet”:** a sorsoló nem tudja, mikor indult a meccs, ezért a bónuszt kézzel add meg (ha a telefonról jött eredmény, kiírja, mennyit számolt a telefon).
- **Le volt zárva a Mac:** nem gond. Amikor újra megnyitod, a sorsoló letölti, ami közben jött (az ntfy kb. 12 óráig őrzi az üzeneteket).
- **Bezárták vagy lekapcsolták a telefont meccs közben:** az óra stopperként megy tovább. Újranyitáskor a valódi hátralévő időt mutatja.
- **Nem jelenik meg a link a sorsolóban:** a Haladó részben nincs megadva, vagy rossz a telefonos oldal címe. Másold be újra (a végén legyen ott a telefon.html).
- **A link rossz kezekbe került:** a Haladó részben az **Új link készítése** gombbal kérhetsz újat. A régi utána nem működik, mindenkinek újra be kell jelentkeznie.
- Mi történt eddig: a **Napló** részben látod, ki jelentkezett be, melyik asztal indult, ki nyert.

## Próbafuttatás a verseny előtt

Csináld meg egyszer 2–3 telefonnal, mielőtt élesben használod:

1. Nyisd meg a sorsolót a Macen fájlként, Chrome-ban, és nézd meg, hogy kiírja-e: **Kapcsolódva**.
2. Jelentkezz be 2–3 telefonról, a többi nevet írd be kézzel (a sorsolóhoz legalább 6 név kell).
3. Sorsolj, jelölj ki telefonokat, küldd ki.
4. Indíts egy meccset, és közben **zárd le a Macet** pár percre. Utána nyisd meg: az órának jól kell állnia.
5. A telefonon **kapcsold le a képernyőt**, majd kapcsold vissza: az idő menjen tovább. Nézd meg azt is, hogy meccs közben ébren marad-e a képernyő.
6. Egy másik meccsnél **kapcsold ki a netet a telefonon**, és úgy küldd be a győztest: a hibaüzenetnek kell megjelennie, és kézzel be tudod írni.
7. Egy asztalnál **állítsd át a telefont** a másik játékosra, és küldd ki újra.

## Tudnivalók

- Minden ingyenes: az ntfy.sh napi 250 üzenetet enged küldőnként, egy 16 fős, 4 fordulós verseny összesen kb. 112 üzenet. A sorsolóban látod, hány üzenetet küldött és fogadott ma a gép.
- Semmi nem küld magától újra, nincs oda-vissza visszaigazolás.
- A játékosok a saját mobilnetjüket használják.
- iPhone-on a hang a némítókapcsolóval elnémulhat. Ezért a fő jelzés a nagy „LEJÁRT” felirat és a piros szín.
- Ha a telefon nem tudja ébren tartani a képernyőt (régebbi iPhone), kiírja. Ilyenkor állítsátok az automatikus zárolást „Soha”-ra, vagy koppintsatok rá néha.
