# Grožio salonų paslaugų ir rezervacijų valdymo sistema

**Kauno technologijos universitetas, informatikos fakultetas**

**Modulis:** Saityno taikomųjų programų projektavimas (T120B165)

**Studentė:** Lina Povilionytė, IFF-3/5

**Vadovai:** Patrikas Armalis, doc. prakt. Rasa Mažutienė

---

## Turinys

1. [Įvadas](#įvadas)
2. [Sprendžiamo uždavinio aprašymas](#1-sprendžiamo-uždavinio-aprašymas)
   - [Sistemos paskirtis](#11-sistemos-paskirtis)
   - [Funkciniai reikalavimai](#12-funkciniai-reikalavimai)
3. [Sistemos architektūra](#2-sistemos-architektūra)
4. [Pasirinktos technologijos](#3-pasirinktos-technologijos)
5. [Išvados ir rekomendacijos](#išvados-ir-rekomendacijos)
6. [Literatūros sąrašas](#literatūros-sąrašas)

---

## 1. Įvadas

Šiuolaikinės grožio paslaugų įmonės susiduria su poreikiu patogiai valdyti teikiamas paslaugas, klientų rezervacijas ir su jomis susijusią informaciją. Tradicinis rezervacijų valdymas telefonu ar kitomis neautomatizuotomis priemonėmis gali apsunkinti tiek klientų aptarnavimą, tiek salonų darbuotojų darbą, todėl aktualu sukurti patogią saityno sistemą, leidžiančią klientams savarankiškai pasirinkti norimą paslaugą ir rezervuoti vizito laiką, o salonų darbuotojams – efektyviai administruoti paslaugas ir rezervacijas.

Šio darbo tikslas – aprašyti kuriamos sistemos paskirtį, funkcinius reikalavimus, architektūrą ir pasirinktas technologijas.

---

## 2. Sprendžiamo uždavinio aprašymas

Šiame skyriuje aprašoma kuriama sistema, jos paskirtis bei pagrindiniai funkciniai reikalavimai. Taip pat apibrėžiami pagrindiniai sistemos taikomosios srities objektai ir jų tarpusavio ryšiai.

### 2.1. Sistemos paskirtis

Projekto tikslas – sukurti saityno sistemą, skirtą grožio salonų paslaugų ir klientų rezervacijų valdymui.

Sistema leis klientams peržiūrėti grožio salonų teikiamas paslaugas, jų aprašymus, kainas ir trukmę bei pasirinkti norimą paslaugą ir rezervuoti vizito laiką. Salonų darbuotojai galės valdyti teikiamas paslaugas ir klientų rezervacijas, o administratorius – administruoti sistemos naudotojus, paslaugas bei rezervacijas.

Kuriamą sistemą sudarys grafinė naudotojo sąsaja ir REST principais realizuojama sąsaja (API). Sistemos duomenys bus saugomi reliacinėje duomenų bazėje.

**Pagrindiniai taikomosios srities objektai:**

1. **Grožio salonas** – sistemoje registruojamas grožio salonas, kuriame teikiamos paslaugos;
2. **Paslauga** – konkreti grožio salono teikiama paslauga, pavyzdžiui, kirpimas, manikiūras ar makiažas;
3. **Rezervacija** – kliento užregistruotas konkrečios paslaugos vizitas pasirinktu laiku.

**Objektų hierarchinis ryšys:**

![](https://raw.githubusercontent.com/linapovilionyte/beauty-salon-booking/main/docs/er.png)

_1 pav. Supaprastinta sistemos esybių ir jų ryšių diagrama._

Vienas salonas turi daug paslaugų, viena paslauga – daug rezervacijų. Kiekviena rezervacija priklauso vienam klientui, o kiekvienas darbuotojas priskirtas vienam salonui. Rezervacija gali būti šių būsenų: laukiama, patvirtinta, atšaukta.

### 2.2. Funkciniai reikalavimai

**Neregistruotas naudotojas galės:**

1. peržiūrėti sistemos pagrindinį puslapį;
2. peržiūrėti registruotų grožio salonų sąrašą;
3. peržiūrėti konkretaus grožio salono teikiamas paslaugas;
4. peržiūrėti paslaugos informaciją – pavadinimą, aprašymą, kainą ir trukmę;
5. užsiregistruoti sistemoje;
6. prisijungti prie sistemos.

**Registruotas klientas galės:**

1. atlikti visus neregistruoto naudotojo veiksmus (išskyrus registraciją ir prisijungimą);
2. atsijungti nuo sistemos;
3. sukurti rezervaciją pasirinktai paslaugai;
4. peržiūrėti savo rezervacijų sąrašą ir jų informaciją;
5. keisti savo rezervacijos laiką (kol ji nepatvirtinta);
6. atšaukti savo rezervaciją;
7. redaguoti savo profilio informaciją.

**Salono darbuotojas galės:**

1. prisijungti prie sistemos;
2. atsijungti nuo sistemos;
3. peržiūrėti savo salono paslaugas;
4. sukurti naują paslaugą;
5. redaguoti paslaugos informaciją;
6. pašalinti paslaugą;
7. peržiūrėti savo salono klientų rezervacijas;
8. patvirtinti rezervaciją;
9. atšaukti rezervaciją;
10. redaguoti savo salono informaciją.

**Administratorius galės:**

1. prisijungti prie sistemos;
2. atsijungti nuo sistemos;
3. peržiūrėti ir valdyti (pridėti, redaguoti, trinti) sistemos naudotojus;
4. registruoti salono darbuotojus;
5. peržiūrėti ir valdyti grožio salonus;
6. peržiūrėti ir valdyti paslaugas;
7. peržiūrėti ir valdyti rezervacijas.

**Sistemos rolės**

Numatomos trys pagrindinės naudotojų rolės:

- **klientas** – gali peržiūrėti paslaugas ir rezervuoti vizitus;
- **darbuotojas** – gali administruoti savo salono paslaugas ir rezervacijas;
- **administratorius** – gali administruoti visą sistemą.

---

## 3. Sistemos architektūra

Sistema bus realizuojama taikant kliento–serverio architektūrą.

Numatomos pagrindinės sistemos dalys:

- **kliento pusė (Front-End)** – grafinė naudotojo sąsaja, per kurią naudotojas galės naudotis sistema;
- **serverio pusė (Back-End)** – REST API, atsakinga už verslo logiką, autentifikaciją, autorizaciją ir duomenų apdorojimą;
- **duomenų bazė** – naudojama naudotojų, salonų, paslaugų ir rezervacijų duomenims saugoti;
- **debesų infrastruktūra** – naudojama sistemos komponentams talpinti ir suteikti prieigą prie sistemos internetu.

**Bendra architektūra:**

![](https://raw.githubusercontent.com/linapovilionyte/beauty-salon-booking/main/docs/deployment.png)

_2 pav. Grožio salonų paslaugų ir rezervacijų valdymo sistemos diegimo diagrama._

---

## 4. Pasirinktos technologijos

- **Kliento pusė – [React.js](https://react.dev/).** Grafinė naudotojo sąsaja bus kuriama naudojant JavaScript biblioteką React.
- **Serverio pusė – [Laravel](https://laravel.com/docs) (PHP).** Serverio dalis bus realizuojama naudojant PHP karkasą Laravel.
- **Duomenų bazė – [MySQL](https://dev.mysql.com/doc/).** Naudotojų, salonų, paslaugų ir rezervacijų duomenys bus saugomi reliacinėje duomenų bazėje MySQL.
- **Autentifikacija ir autorizacija – [JWT](https://datatracker.ietf.org/doc/html/rfc7519).** Naudotojų tapatybei patvirtinti bus naudojami JSON Web Token (JWT) žetonai. Bus naudojami trumpai galiojantys prieigos žetonai ir ilgiau galiojantys atnaujinimo žetonai.
- **API architektūra – REST.** Sąsaja bus kuriama laikantis REST principų: ištekliai (salonai, paslaugos, rezervacijos) identifikuojami URL adresais, veiksmai atliekami standartiniais HTTP metodais (GET, POST, PUT, DELETE), o duomenys perduodami JSON formatu.
- **API dokumentacija – [OpenAPI / Swagger](https://spec.openapis.org/oas/latest.html).** Sąsajų specifikacija bus aprašoma pagal OpenAPI standartą.
- **Debesų platforma – [Microsoft Azure](https://azure.microsoft.com/).** Sistema bus patalpinta Microsoft Azure platformoje, kad ją būtų galima pasiekti internetu.

---

## 5. Išvados ir rekomendacijos

1. Apibrėžta kuriamos grožio salonų paslaugų ir rezervacijų valdymo sistemos paskirtis bei pagrindinės funkcijos.
2. Išskirti pagrindiniai taikomosios srities objektai: grožio salonas, paslauga ir rezervacija, tarp kurių nustatyti prasminiai ir hierarchiniai ryšiai.
3. Nustatytos pagrindinės sistemos naudotojų rolės: klientas, darbuotojas ir administratorius, kurioms bus taikomos skirtingos prieigos teisės.
4. Numatyta sistemos architektūra, apimanti grafinę naudotojo sąsają, REST API, duomenų bazę bei debesų infrastruktūrą.
5. Toliau projektuojant ir realizuojant sistemą rekomenduojama užtikrinti REST principų laikymąsi, tinkamą autentifikacijos ir autorizacijos mechanizmų įgyvendinimą bei aiškią API dokumentaciją naudojant OpenAPI specifikaciją.
6. Rekomenduojama sistemą projektuoti taip, kad ateityje būtų galima išplėsti jos funkcionalumą, pavyzdžiui, papildyti darbuotojų darbo grafikų valdymu, paslaugų kategorijomis, klientų atsiliepimais ar automatiniu priminimu apie rezervacijas siuntimu.

---

## 6. Literatūros sąrašas

1. KAUNO TECHNOLOGIJOS UNIVERSITETAS. T120B165 Saityno taikomųjų programų projektavimas Tomas Blažauskas. Moodle [interaktyvus]. Prieiga per internetą: https://moodle.ktu.edu/course/view.php?id=932. [Žiūrėta 2026-09-21].