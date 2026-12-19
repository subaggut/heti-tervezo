# Heti tervező

Egyfájlos, telefonra szánt heti tervező: backlog, heti sprint bővíthető kategóriákkal és oszlopokkal, részfeladatok, heti naptár és automatikus vasárnapi zárás.

- **Nincs fiók, nincs felhő, nincs regisztráció.** Minden adat csak az adott telefon böngészőjében marad (localStorage).
- **Tiszta lappal indul.** Az alkalmazásban nincs semmilyen személyes adat; mindenki a sajátját viszi fel, vagy egy mentésfájlból tölti be.

## Fájlok

| Fájl | Mire való |
| --- | --- |
| `index.html` | Maga az alkalmazás (minden kód egy fájlban) |
| `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png` | A kezdőképernyőre tett ikon és név |
| `sw.js` | Offline működés: az első megnyitás után internet nélkül is indul |

## Közzététel GitHub Pages-en

1. Hozz létre egy új GitHub-tárolót, és töltsd fel ide a mappa tartalmát (csak ezt a mappát, személyes mentésfájlt ne).
2. A tárolóban: **Settings → Pages → Build and deployment → Deploy from a branch**, ág: `main`, mappa: `/ (root)`.
3. Pár perc múlva az oldal elérhető a `https://<felhasználónév>.github.io/<tároló>/` címen.

Bármilyen más statikus tárhely is jó (pl. Netlify, Cloudflare Pages). Helyben kipróbálni: `python3 -m http.server` a mappában, majd `http://localhost:8000`.

## Telepítés a telefonra

- **iPhone (Safari):** nyisd meg a linket → Megosztás gomb → **Főképernyőhöz adás**.
- **Android (Chrome):** nyisd meg a linket → ⋮ menü → **Hozzáadás a kezdőképernyőhöz** / **Alkalmazás telepítése**.

Ezután ikonról, teljes képernyőn és internet nélkül is indul.

## Adatok mentése

Beállítások → **Mentés fájlba** egy `.json` fájlt tölt le; **Visszaállítás fájlból** ezt tölti vissza (akár másik telefonon). Érdemes időnként menteni, mert a böngészőadatok törlése vagy telefoncsere az adatokat is viszi.

## Működés röviden

- **Új feladat:** minden lista alján lévő „Új feladat…” sorba írva, Enterrel. Több sor bemásolása több feladatot ad. Az „1.) … 2.) …” formájú szövegnél felajánlja a részfeladatokra bontást.
- **Részfeladat:** a feladat alatt „+ lépés”, majd pipálható lista.
- **Kategóriák:** a ceruzával átnevezhetők, „+ Új kategória” / „+ Új főkategória” gombbal bővíthetők.
- **Oszlopok:** a hét nézet fülei mellett „+” gombbal új oszlop vehető fel; a Kész mindig az utolsó.
- **Heti zárás** (alapból vasárnap 22:00, a Beállításokban módosítható): a kész feladatok az Archívumba kerülnek, a befejezetlenek átmennek a következő hétre („Áthozva n×”), a jövő hétre betervezettek lesznek az új hét. A zárás a zárási időpont utáni első megnyitáskor fut le, visszamenőleg is.
- **Ismétlődő feladat:** csak ha a feladat részleteinél „Hetente”-re állítod.
- **Óraszámbecslés:** a Beállításokban kapcsolható be.
