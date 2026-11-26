# 5. Išvados

1. Buvo naudota hierarchinė resursų struktūra. Tai leido API metodus išdėstyti nuosekliai, o puslapiavimas, filtravimas ir `_links` nuorodos leido naudotojo sąsajai nesikonstruoti adresų pačiai.
2. Buvo pasirinkta naudoti JWT. JWT su role žetone leidžia API tikrinti teises be papildomų užklausų į duomenų bazę. Trumpalaikis prieigos žetonas kartu su besikeičiančiu atnaujinimo žetonu sumažina pavogto žetono riziką, o naudotojui nereikia dažnai jungtis iš naujo.
3. Per Figma buvo sudaryti ir iteruoti tinklalapio dizaino griaučiai, kas leido iš anksto susiplanuoti visų elementų išdėstymą ir kaip jie bus sudėlioti galutiniame tinklalapyje ir taip visi langai gali palaikyti pastovią stilistiką. Taip pat buvo galima iš karto susiplanuoti, kaip sąsaja turėtų atrodyti, kad būtų patogi ir kompiuteryje, ir telefone.
4. Pastebėta, jog naudojant nemokamą planą per Microsoft Azure, neaktyvūs API ir duomenų bazė "užmiega", todėl pirma užklausa po pertraukos gali užtrukti iki minutės. Tai nėra problema nedidelio masto projektui kaip šiam, tačiau tai gali sukelti sulėtintą kreipimąsi į serverį ir tai netiktų didesnės apimties produktui.


← [[4. API specifikacija|4 API specifikacija]]
