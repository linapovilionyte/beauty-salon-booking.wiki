# Grožio salonų paslaugų ir rezervacijų valdymo sistema

**Kauno technologijos universitetas, informatikos fakultetas**

**Modulis:** Saityno taikomųjų programų projektavimas (T120B165)

**Studentė:** Lina Povilionytė, IFF-3/5

**Vadovai:** Patrikas Armalis, doc. prakt. Rasa Mažutienė

---

## Turinys

1. [Įvadas](##Įvadas)
2. [Sprendžiamo uždavinio aprašymas](#1-sprendžiamo-uždavinio-aprašymas)
   - [Sistemos paskirtis](#11-sistemos-paskirtis)
   - [Funkciniai reikalavimai](#12-funkciniai-reikalavimai)
3. [Sistemos architektūra](#2-sistemos-architektūra)
4. [Pasirinktos technologijos](#3-pasirinktos-technologijos)
5. [Naudotojo sąsajos projektavimas ir realizavimas](#naudotojo-sąsajos-projektavimas-ir-realizavimas)
6. [Išvados ir rekomendacijos](#išvados-ir-rekomendacijos)
7. [Literatūros sąrašas](#literatūros-sąrašas)

---

## 1. Įvadas

Šiuolaikinės grožio paslaugų įmonės susiduria su poreikiu patogiai valdyti teikiamas paslaugas, klientų rezervacijas ir su jomis susijusią informaciją. Tradicinis rezervacijų valdymas telefonu ar kitomis neautomatizuotomis priemonėmis gali apsunkinti tiek klientų aptarnavimą, tiek salonų darbuotojų darbą, todėl aktualu sukurti patogią saityno sistemą, leidžiančią klientams savarankiškai pasirinkti norimą paslaugą ir rezervuoti vizito laiką, o salonų darbuotojams – efektyviai administruoti paslaugas ir rezervacijas.

Šio darbo tikslas – aprašyti kuriamos sistemos paskirtį, funkcinius reikalavimus, architektūrą ir pasirinktas technologijas.

---

## 2. Sprendžiamo uždavinio aprašymas

Šiame skyriuje aprašoma kuriama sistema, jos paskirtis bei pagrindiniai funkciniai reikalavimai. Taip pat apibrėžiami pagrindiniai sistemos taikomosios srities objektai ir jų tarpusavio ryšiai.

### 2.1. Sistemos paskirtis

Projekto tikslas – sukurti saityno sistemą, skirtą grožio salonų paslaugoms ir klientų rezervacijoms valdyti.

Sukurta sistema ledžia lankytojams peržiūrėti grožio salonų sąrašą, jų teikiamas paslaugas, paslaugų aprašymus, kainas ir trukmę. Norėdamas rezervuoti vizito laiką, naudotojas turi užsiregistruoti ir prisijungti prie sistemos. Prisijungęs klientas gali sukurti rezervaciją, peržiūrėti savo rezervacijas, jas redaguoti ir ištrinti.

Administratorius gali valdyti sistemoje registruotus salonus, jų paslaugas ir klientų rezervacijas. Sistemoje taip pat numatyta darbuotojo rolė, kuriai backend dalyje įgyvendintos atitinkamos prieigos teisės, tačiau atskira darbuotojo naudotojo sąsaja nėra realizuota.

Sistemą sudaryta iš grafinės naudotojo sąsajos ir REST principais realizuotos taikomųjų programų sąsajos (API). Duomenys augomi reliacinėje MariaDB duomenų bazėje. Naudotojų autentifikacijai ir prieigos teisių valdymui naudojamas JWT mechanizmas.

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

1. peržiūrėti pagrindinį sistemos puslapį;
2. peržiūrėti grožio salonų sąrašą;
3. užsiregistruoti sistemoje;
4. prisijungti prie sistemos.

**Registruotas klientas galės:**

1. atlikti neregistruotam naudotojui prieinamus veiksmus;
2. atsijungti nuo sistemos;
3. sukurti pasirinktos paslaugos rezervaciją;
4. peržiūrėti savo rezervacijų sąrašą ir jų informaciją;
5. redaguoti savo rezervacijas;
6. ištrinti savo rezervacijas;.

**Administratorius galės:**

1. prisijungti ir atsijungti nuo sistemos;
2. peržiūrėti, kurti, redaguoti ir pašalinti grožio salonus;
3. peržiūrėti, kurti, redaguoti ir pašalinti paslaugas;
4. peržiūrėti visas sistemos rezervacijas;
5. redaguoti ir ištrinti rezervacijas.

**Salono darbuotojo rolė**

Sistemoje numatyta darbuotojo rolė, kuriai backend dalyje realizuotos prieigos teisės, leidžiančios valdyti tik darbuotojui priskirto salono paslaugas ir rezervacijas. Darbuotojų paskyros sukuriamos rankiniu būdu, naudojant Laravel Tinker aplinką. Atskira darbuotojmas skirta grafinė sąsaja nėra realizuota.

**Sistemos naudotojų rolės**

Numatomos trys pagrindinės naudotojų rolės:

- **klientas** – gali peržiūrėti salonus bei paslaugas ir valdyti savo rezervacijas;
- **darbuotojas** – backend dalyje turi teises administruoti savo salonui priklausančias paslaugas ir rezervacijas;
- **administratorius** – gali administruoti sistemos salonus, paslaugas ir rezervacijas.

---

## 3. Sistemos architektūra

Sistema realizuota taikant kliento–serverio architektūrą. Ją sudaro grafinė naudotojo sąsaja (frontend), serverio pusė (backend) ir reliacinė duomenų bazė. Frontend ir backend sąveikauja naudodami REST API, o duomenys perduodami JSON formatu.

Numatoma sistemą talpinti Microsoft Azure debesų platformoje. Diegimo diagramoje pavaizduota planuojama sistemos komponentų išdėstymo debesų infrastruktūroje schema.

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

### API dokumentacija

Sistemos REST API dokumentacijai parengta OpenAPI 3.0.3 specifikacija, saugoma projekto GitHub repozitorijoje faile openapi.yaml. Joje aprašyti autentifikacijos, salonų, paslaugų ir rezervacijų valdymo galiniai taškai, naudojami HTTP metodai, užklausų duomenų struktūros, autentifikacijos reikalavimai ir galimi atsakymų kodai. Specifikacija taip pat pateikia JSON užklausų pavyzdžius. Ji leidžia lengviau suprasti API veikimą ir palengvina jos testavimą bei tolesnį palaikymą.

[OpenAPI](https://raw.githubusercontent.com/linapovilionyte/beauty-salon-booking/main/docs/openapi.yaml)

---

## 5. Naudotojo sąsajos projektavimas ir realizavimas

Prieš kuriant sistemos naudotojo sąsają buvo parengti trys prototipai (_wireframes_), kuriuose numatyta pagrindinių puslapių struktūra ir svarbiausių funkcinių elementų išdėstymas. Prototipai padėjo suplanuoti naudotojo sąsajos struktūrą prieš pradedant jos realizavimą.

![](https://raw.githubusercontent.com/linapovilionyte/beauty-salon-booking/main/docs/wireframe-pagrindinis-puslapis.png)

_3 pav. Pagrindinio puslapio prototipas._

![](https://raw.githubusercontent.com/linapovilionyte/beauty-salon-booking/main/docs/wireframe-rezervacijos-puslapis.png)

_4 pav. Rezervacijos puslapio prototipas._

![](https://raw.githubusercontent.com/linapovilionyte/beauty-salon-booking/main/docs/wireframe-administratoriaus-puslapis.png)

_5 pav. Administratoriaus puslapio prototipas._

Parengti šie prototipai:

1. **pagrindinio puslapio prototipas** - numatyta navigacijos juosta, pagrindinė informacinė sekcija, salonų ir paslaugų pristatymasbei puslapio poraštė;
2. **rezervacijos puslapio protoripas** - numatyta rezervacijos forma, kurioje klientas gali pasirinkti paslaugą, įvesti savo kontaktinius duomenis ir nurodyti pageidaujamą vizito datą bei laiką;
3. **administratoriaus puslapio prototipas** - numatytos salonų, paslaugų ir rezervacijų valdymo lentelės bei duomenų administravimo veiksmai.

Prototipai parengti naudojant „diagrams.net“ įrankį. Juose pateiktos planuojamos naudotojo sąsajos struktūros, todėl jie nėra galutinio grafinio dizaino atvaizdai.

Realizuojant sistemą buvo sukurta „React“ pagrindu veikianti grafinė naudotojo sąsaja. Ji pritaikyta skirtingų dydžių ekranams, o pagrinidiniai naudotojo veiksmai atliekami per aiškiai išdėstytus meniu, formas ir valdymo elementus.

![](https://raw.githubusercontent.com/linapovilionyte/beauty-salon-booking/main/docs/screenshot-home.png)

_6 pav. Pagrindinis puslapis._

![](https://raw.githubusercontent.com/linapovilionyte/beauty-salon-booking/main/docs/screenshot-login.png)

_7 pav. Prisijungimo langas._

![](https://raw.githubusercontent.com/linapovilionyte/beauty-salon-booking/main/docs/screenshot-reservations.png)

_8 pav. Kliento rezervacijų puslapis._

![](https://raw.githubusercontent.com/linapovilionyte/beauty-salon-booking/main/docs/screenshot-admin.png)

_9 pav. Administratoriaus valdymo skydelis._

---

## 6. Išvados ir rekomendacijos

1. Sukurta grožio salonų paslaugų ir rezervacijų valdymo sistema, leidžianti lankytojams peržiūrėti salonus bei jų teikiamas paslaugas, o registruotiems klientams – kurti, peržiūrėti, redaguoti ir ištrinti savo rezervacijas.

2. Realizuotas sistemos administravimo funkcionalumas, suteikiantis administratoriui galimybę kurti, peržiūrėti, redaguoti ir šalinti salonus bei paslaugas, taip pat peržiūrėti ir administruoti rezervacijas.

3. Įgyvendinta kliento–serverio architektūra, naudojant „React“ grafinę naudotojo sąsają, „Laravel“ REST API ir „MariaDB“ duomenų bazę. Naudotojų autentifikacijai ir prieigos teisių valdymui pritaikytas JWT mechanizmas.

4. Sistemoje realizuotos trys naudotojų rolės – klientas, darbuotojas ir administratorius. Skirtingoms rolėms taikomos atskiros prieigos teisės, o darbuotojo funkcionalumas šiuo metu įgyvendintas backend dalyje.

5. Parengta OpenAPI specifikacija, aprašanti pagrindinius API galinius taškus, užklausų duomenų struktūras, autentifikacijos reikalavimus ir galimus atsakymus. Tai palengvina API supratimą ir tolimesnį sistemos palaikymą.

6. Projektuojant ir realizuojant sistemą įgyta praktinės patirties kuriant viso ciklo saityno taikomąją programą: projektuojant duomenų bazę, kuriant REST API, įgyvendinant autentifikaciją, valdant naudotojų teises ir kuriant prisitaikančią grafinę sąsają.

7. Toliau tobulinant sistemą rekomenduojama sukurti atskirą darbuotojo grafinę sąsają, įgyvendinti darbuotojų paskyrų registravimą per administratoriaus sąsają, papildyti sistemą darbo grafikų valdymu, automatinių priminimų apie rezervacijas siuntimu ir klientų atsiliepimų funkcionalumu.

---

## 7. Literatūros sąrašas

1. KAUNO TECHNOLOGIJOS UNIVERSITETAS. T120B165 Saityno taikomųjų programų projektavimas Tomas Blažauskas. Moodle [interaktyvus]. Prieiga per internetą: https://moodle.ktu.edu/course/view.php?id=932. [Žiūrėta 2026-09-21].