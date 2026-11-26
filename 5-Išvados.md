# 5. Išvados

Projekto tikslas buvo sukurti ir debesyje patalpinti muzikos atsiliepimų sistemą su REST API, autentifikacija ir prisitaikančia naudotojo sąsaja. Tikslas pasiektas: 1.2 skyriuje aprašyti funkciniai reikalavimai realizuoti, o visi jie, išskyrus naudotojų sąrašą ir rolių keitimą (tik per API), pasiekiami per naudotojo sąsają.

*5.1 lentelė. Projekto rezultatų suvestinė*

| Sritis | Rezultatas |
|---|---|
| Dalykinės srities objektai | 3 hierarchiniai objektai (albumas → daina → atsiliepimas) su pilnu CRUD, taip pat naudotojų paskyros |
| API | 29 metodai, aprašyti OpenAPI specifikacijoje su atsako kodais ir pavyzdžiais |
| Autentifikacija | JWT prieigos žetonas su role (15 min.) ir besikeičiantis atnaujinimo žetonas (7 d.); rolės: svečias, naudotojas, administratorius |
| Testavimas | Postman rinkinys: 63 užklausos ir 123 patikros, apimančios sėkmingus ir klaidų (400, 401, 403, 404, 409, 422) atvejus |
| Naudotojo sąsaja | 3 pagrindinių langų wireframe'ai, 7 puslapiai, 7 modaliniai langai, 1 lūžio taškas (768 px) |
| Diegimas | 3 Azure resursai (Static Web Apps, App Service, SQL Database), 2 GitHub Actions procesai |

**Išvados:**

1. Hierarchinė resursų struktūra (`/albums/{id}/songs/{id}/reviews/{id}`) leido API metodus išdėstyti nuosekliai, o puslapiavimas, filtravimas ir `_links` nuorodos leido naudotojo sąsajai nesikonstruoti adresų pačiai.
2. JWT su role žetone leidžia API tikrinti teises be papildomų užklausų į duomenų bazę. Trumpalaikis prieigos žetonas kartu su besikeičiančiu atnaujinimo žetonu sumažina pavogto žetono riziką, o naudotojui nereikia dažnai jungtis iš naujo.
3. Vieninga klaidų struktūra (`application/problem+json`) su laukų klaidomis leido naudotojo sąsajoje rodyti klaidas prie konkrečių formos laukų.
4. Pirmiausia suprojektavus wireframe'us, visi langai gavo vienodą išdėstymą; vieno lūžio taško pakako, kad sąsaja būtų patogi ir kompiuteryje, ir telefone.
5. Atskirai talpinant naudotojo sąsają (Static Web Apps) ir API (App Service), kiekviena dalis diegiama nepriklausomai, nors abi laikomos vienoje Git saugykloje. Saugiam veikimui debesyje būtina teisingai sukonfigūruoti CORS ir slaptų raktų saugojimą.
6. Nemokami Azure planai tinka mokomajam projektui, tačiau neaktyvūs API ir duomenų bazė „užmiega“, todėl pirma užklausa po pertraukos gali užtrukti iki minutės.

**Tobulinimo galimybės:** atsiliepimų naudingumo vertinimas, albumų viršelių įkėlimas į Azure Blob Storage, automatiniai integraciniai testai GitHub Actions procese, mokamas Azure planas be „užmigimo“.


---

← [[4. API specifikacija|4 API specifikacija]]
