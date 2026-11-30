# Vizsgaremek2026-2027
Kánnár Ádám – Ötvös Barnabás

## Vidéki sportegyesület működését elősegítő alkalmazás

**Projektterv:**  
Egy vidéki sportegyesület napi működését, tag- és edzőnyilvántartását, tagdíj- és pénzügyi adminisztrációját, edzés- és eseménynaptárát, valamint szertárkészletét támogató webalkalmazás MySQL, Node.js, Express és React segítségével.

---

1. [A projekt célja](#1-a-projekt-célja)
2. [Funkcionális követelmények](#2-funkcionális-követelmények)
3. [Rendszerarchitektúra](#3-rendszerarchitektúra)
4. [Adatmodell](#4-adatmodell)
5. [Egyed–kapcsolat diagram](#5-egyedkapcsolat-diagram)
6. [Adatbázistáblák](#6-adatbázistáblák)
7. [REST API terv](#7-rest-api-terv)
8. [React felület](#8-react-felület)
9. [Projektstruktúra](#9-projektstruktúra)
10. [Fejlesztési ütemterv](#10-fejlesztési-ütemterv)
11. [Üzleti szabályok](#11-üzleti-szabályok)
12. [Tesztelési terv](#12-tesztelési-terv)
13. [Dokumentáció és források](#13-dokumentáció-és-források)
14. [Projektcsapat és feladatmegosztás](#14-projektcsapat-és-feladatmegosztás)
15. [Telepítés és futtatás](#15-telepítés-és-futtatás)
16. [Átadási feltételek](#16-átadási-feltételek)

---

## 1. A projekt célja
A projekt célja egy olyan komplex webes szoftveralkalmazás elkészítése, amely valódi problémára nyújt hatékony megoldást: jelentősen megkönnyíti egy vidéki sportegyesület napi működését, adminisztrációját és belső kommunikációját. A kisebb egyesületek gyakran szembesülnek azzal a kihívással, hogy a tagjaik nyilvántartása, a tagdíjak beszedése, az edzéslátogatottság, a pénzügyek és a kiadott felszerelések nyomon követése papír alapon történik.
Az általunk fejlesztendő rendszer egyetlen központi, könnyen kezelhető és átlátható platformra terelné ezeket a folyamatokat. A React a felhasználói felületet, a Node.js + Express a REST API-t, a MySQL pedig az adatok tartós tárolását biztosítja. Az alkalmazás reszponzív kialakításának köszönhetően mind asztali, mind mobil eszközökön optimális felhasználói élményt nyújtana az egyesületi vezetők, az edzők és a sportolók számára egyaránt.


## 2. Funkcionális követelmények

| Modul | Elvárt funkció |
| :--- | :--- |
| **Tag- és edzőnyilvántartás** | Sportolók, edzők és vezetők adatainak tárolása, tagsági státuszok, sportorvosi érvényesség és elérhetőségek kezelése |
| **Sportágak és csoportok** | Sportágak, korosztályok és csoportok nyilvántartása, havi tagdíjak beállítása |
| **Edzés- és eseménynaptár** | Edzések, mérkőzések és egyesületi események helyszínének és időpontjának rögzítése |
| **Jelenléti ív** | Digitális jelenléti ívek vezetése eseményenként, sportorvosi és tagdíj-figyelmeztetésekkel |
| **Tagdíj és pénzügy** | Havi tagdíj-előírások és befizetések kezelése (egyedi kedvezménnyel), valamint bevételek és kiadások nyilvántartása |
| **Szertár nyilvántartás** | Sporteszközök (pl. labda, stoplis cipő) nyilvántartása, kiadása sportolóknak és visszavétele |
| **Felhasználók** | Vezető, edző és sportoló szerepkörök és jogosultságok kezelése |

## 3. Rendszerarchitektúra
```mermaid
flowchart TD
    FE[React frontend] -->|HTTP / JSON| BE[Node.js + Express REST API]
    BE -->|SQL| DB[(MySQL)]
    PMA[phpMyAdmin] --> DB
```
## 4. Adatmodell
[![Adatmodell](./adatmodell.png)](https://raw.githubusercontent.com/kannaradam/Vizsgaremek2026-2027/main/adatmodell.png)

*(A teljes méretű nézethez kattints a képre!)*

## 5. Egyed–kapcsolat diagram
```mermaid
Egyed-kapcsolat diagram
    FELHASZNALOK ||--o{ SZEREPKOROK : "rendelkezik (N:M)"
    FELHASZNALOK ||--o| EDZOK : "edzői profil"
    FELHASZNALOK ||--o| SPORTOLOK : "sportolói profil"
    FELHASZNALOK ||--o{ BEFIZETESEK : "rögzíti"
    FELHASZNALOK ||--o{ FELSZERELES_KIADASOK : "kiadja"

    SPORTAGAK ||--o{ CSOPORTOK : "tartozik hozzá"
    KOROSZTALYOK ||--o{ CSOPORTOK : "besorolás"
    EDZOK ||--o{ CSOPORTOK : "vezeti"

    SPORTOLOK ||--o{ SPORTOLO_TAGSAGOK : "tagja"
    CSOPORTOK ||--o{ SPORTOLO_TAGSAGOK : "tagjai"
    TAGSAG_STATUSZOK ||--o{ SPORTOLO_TAGSAGOK : "státusza"

    CSOPORTOK ||--o{ ESEMENYEK : "szervezi"
    HELYSZINEK ||--o{ ESEMENYEK : "helyszíne"
    ESEMENYEK ||--o{ JELENLETI_IV : "rögzítve"
    SPORTOLOK ||--o{ JELENLETI_IV : "részt vesz"

    SPORTOLO_TAGSAGOK ||--o{ TAGDIJ_ELOIRASOK : "előírás"
    TAGDIJ_ELOIRASOK ||--o{ BEFIZETESEK : "teljesítés"

    SPORTAGAK ||--o{ FELSZERELESEK : "eszközei"
    FELSZERELESEK ||--o{ FELSZERELES_KIADASOK : "kölcsönzése"
    SPORTOLOK ||--o{ FELSZERELES_KIADASOK : "kölcsönzi"
```
## 6. Adatbázistáblák


## 7. REST API terv


## 8. React felület


## 9. Projektstruktúra


## 10. Fejlesztési ütemterv


## 11. Üzleti szabályok


## 12. Tesztelési terv


## 13. Dokumentáció és források


## 14. Projektcsapat és feladatmegosztás


## 15. Telepítés és futtatás


## 16. Átadási feltételek

