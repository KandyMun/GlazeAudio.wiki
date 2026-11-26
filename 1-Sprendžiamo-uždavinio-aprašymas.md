# 1. Sprendžiamo uždavinio aprašymas

## 1.1. Sistemos paskirtis

Projekto tikslas – suteikti patogią platformą, kurioje būtų galima greitai ir nesudėtingai pamatyti, kaip kiti žmonės vertina muziką ir kodėl.

Veikimo principas – pačią kuriamą platformą sudaro dvi dalys: internetinė aplikacija, kuria naudojasi įvairūs naudotojai ir administratorius, bei aplikacijų programavimo sąsaja (angl. trump. API).

Naudotojas be paskyros turės galimybę peržiurėti visus albumus ir juose esančią muziką. Norėdamas pasinaudoti platesnėmis funkcijomis, jam reikės prisiregistruoti, o tuomet jis galės palikti atsiliepimus apie konkrečią dainą ir įvertindamas skirtingus dainos aspektus reitingu 0 iki 5 bei juos pakomentuodamas, pvz. dainos žodžius, melodiją, nuotaiką, išraiškingumą. Pagal sudarytus atsiliepimus, visi naudotojai galės nesunkiai nuspręsti, ar jiems ta daina patiktų jos neklausius. Šie atsiliepimai taip pat persilieja į albumą, kurioje yra nurodyta daina. Administratorius yra atsakingas albumų ir jų dainų papildymu, taip pat gali moderuoti atsiliepimus kurie gali būti parašyti su blogais ketinimais.

## 1.2. Funkciniai reikalavimai

**Neregistruotas naudotojas gali:**
- Peržiūrėti albumus, jų dainas ir atsiliepimus
- Filtruoti albumus (pavadinimas ar atlikėjas, žanras, metai) ir dainos atsiliepimus (pagal įvertinimą)
- Peržiūrėti viešus naudotojų profilius
- Susikurti paskyrą

**Registruotas sistemos naudotojas gali:**
- Prisijungti prie platformos ir atsijungti nuo jos
- Rašyti atsiliepimus dainoms
- Redaguoti ir trinti savo atsiliepimus
- Redaguoti savo paskyros duomenis ir keisti slaptažodį
- Ištrinti savo paskyrą

**Administratorius gali:**
- Papildyti, redaguoti ir pašalinti albumus ir dainas sistemoje
- Trinti kenksmingus naudotojų atsiliepimus
- Trinti naudotojų paskyras
- Per API peržiūrėti naudotojų sąrašą ir keisti naudotojų roles

**Nefunkciniai reikalavimai:**
- Autentifikacija ir autorizacija naudojant JWT; naudotojo rolė (`User` arba `Admin`) saugoma žetone
- Prieigos žetonas galioja 15 min., atnaujinimo žetonas – 7 d. ir kiekvieną kartą pakeičiamas nauju
- Slaptažodžiai saugomi kaip PBKDF2 maišos su druska
- API duomenis grąžina JSON formatu, klaidas – `application/problem+json` (RFC 9457) formatu
- Naudotojo sąsaja prisitaiko prie ekrano dydžio (lūžio taškas ties 768 px)


---

← [[Pradžia|Home]]  ·  [[2. Sistemos architektūra|2 Sistemos architektūra]] →
