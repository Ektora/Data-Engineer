# A projekt alatt elkészített feladatok

## 7. heti házi feladat – Spotify lejátszási lista elemzése

### A feladat célja

A Spotify lejátszási lista JSON-formátumú adatainak beolvasása és feldolgozása Python segítségével, Jupyter Notebook környezetben.

### Feladatok

- A 31. zeneszám nevének meghatározása.
- Az 50 zeneszám összesített lejátszási számának kiszámítása.
- A legkevesebbszer lejátszott zeneszám meghatározása és nevének kiírása f-string használatával.

### Adatforrás

A `spotify_playlist.json` fájl 50 zeneszám adatait tartalmazza, többek között a zeneszámok nevét és lejátszási számát.


## 11. heti házi feladat - Adatbázis lekérdezések

### A feladat célja

A Taxi tény táblából és a hozzá tartozó dimenzió táblákból különböző aggregált adatok lekérdezése

### Feladatok

- A 10 legnagyobb bevételű taxitársaság
- A 10 legtöbb utazást indító városrész
- Taxiutazások száma a hét napjai szerint

### Adatforrás

A `fact_taxi_trips` tábla és a hozzá tartozó dimenzió táblák

## 12. heti vizsga feladat - Kimutatások készítése

### Vizualizációk

#### 1. A 10 legnagyobb viteldíjbevételű taxitársaság

A diagram a vizsgált időszak 10 legnagyobb összesített viteldíjbevételével rendelkező taxitársaságát mutatja be.

![Taxitársaságok viteldíjbevétele](images/01_company_revenue.png)

#### 2. A 10 legtöbb taxiutazást indító körzet

A diagram azokat a körzeteket mutatja be, ahonnan a legtöbb taxiutazás indult. Segítségével azonosíthatók a taxiutazások iránti legnagyobb kereslettel rendelkező területek.

![Indulási körzetek](images/02_pickup_areas.png)

#### 3. Taxiutazások száma óránként

A diagram bemutatja, hogyan változik a taxiutazások száma a nap folyamán. Segítségével meghatározhatók a legforgalmasabb időszakok.

![Taxiutazások száma óránként](images/03_hourly_trips.png)

#### 4. Taxiutazások száma fizetési módonként

A diagram a taxiutazások számát mutatja be fizetési módok szerinti bontásban. Segítségével meghatározhatók az utasok által leggyakrabban használt fizetési módok.

![Fizetési módok](images/04_payment_types.png)

#### 5. Hétköznapi és hétvégi taxiutazások megoszlása

A kördiagram a hétköznapokon és hétvégéken történt taxiutazások százalékos megoszlását mutatja be a vizsgált időszakban.

![Hétköznapi és hétvégi taxiutazások](images/05_weekday_weekend.png)