# Pakeitimai

## 0.18.1

- Statistikos puslapis: pataisyta klaida „Blocked.“ jungiantis su teisingu slaptažodžiu.
- Balsas: žaidimai palaukia, kol įrenginys įkels lietuvišką balsą, ir nebepradeda kalbėti svetimu.
- ⚙️ matosi, kuris balsas naudojamas, o jei lietuviško nėra – kaip jį gauti.

## 0.18.0

Visi žaidimai dabar mokosi kartu su vaiku – nuo 4 iki 8 metų.

- **Užduotys pagal vaiką.** Dažniau klausiama to, ko jis dar nemoka; suklydus tas pats grįžta po kelių užduočių. Sekasi – truputį sunkiau, nesiseka – lengviau. Mažiausiems raidės atsiranda po kelias, ne visa abėcėlė iš karto.
- **Užduotys pagal amžių.** 4 m. – pirmas garsas ir skaičiavimas iki 5; 6 m. – trūkstama raidė („k?tė“), skaičių eilė, atimtis; 7–8 m. – skaičiai iki 20, „7 + ? = 12“, daugyba, žodžiais užrašyti skaičiai. Amžius nustatomas ⚙️.
- **Užduotis visą laiką matoma** didelė viršuje (anksčiau po dviejų sekundžių dingdavo). Palietus – pakartojama balsu.
- 🦉 **Mini iššūkis tarp lygių**: du trys klausimai iš to, ką vaikas žaidžia rečiausiai (laikrodis, pinigai, formos, raštai, „kas netinka“). Praleisti ar išeiti negalima, bet ir užstrigti neįmanoma – klaidingi atsakymai dingsta. Už įveiktą – dvi žvaigždutės. Ne dažniau kaip kas kelias minutes, žaidimuose dviese jo nėra.
- 💡 **Pamokėlės**: suklydus su laikrodžiu ar veiksmais parodoma, kaip tai veikia – rodyklės paaiškinamos po vieną, taškai pridedami ar išbraukiami skaičiuojant balsu. Jei tema sekasi sunkiai, pavyzdys parodomas iš anksto ir ji pasitaiko dažniau.
- 🔊 **Nereikia mokėti skaityti**: suklydus klausimas pakartojamas balsu, ilgiau patylėjus – irgi, o palietus užduotį viršuje jis ištariamas visuose žaidimuose.
- ✏️ **Rašau raides, skaičius ir savo vardą**: brūkšnys po brūkšnio, teisinga tvarka ir kryptimi, o paskui – be takelio.
- 📖 **Skaitau**: perskaityk žodį ir rask paveikslėlį – balionuose, timpoje, mašinytėje ir atminties kortelėse.
- 🧱 Raidžių tetris moko rašyti žodį: figūrėlė laukia, kol parinksi kitą raidę. Vyresniems – skaičiavimas kas du.
- 😋 Skaičiuok: nauja atimtis – suvalgyk obuolius ir suskaičiuok, kiek liko.
- 🔺 Spalvos ir formos: „paliesk mažą raudoną trikampį“.
- 🕓 Laikrodis: ketvirčiai („Be ketvirčio ketvirta“).
- ⚡ Kas greitesnis: kiekvienas vaikas gauna savo amžiaus užduotis ir sprendžia savo tempu.
- 🚂 Kamuoliukai: tinka A ir a, 5, penki taškai ir 4+1. 🚌 Autobusai: matosi, kas laukia ir kiek jų.
- 🃏 Atmintis: naujos poros – A ir a, žodis ir paveikslėlis, veiksmas ir atsakymas; kortelių skaičius pagal amžių.
- Raidė „Į“ nebepanaši į šauktuką; pataisyti linksniai („penkis kamuoliukus“, „dvi morkos“).

## 0.17.0

- 🚗 Naujas žaidimas „Dovanų mašinytė“: lapinas veža dovanas po snieguotą kalnų miestelį. Vaikas suranda namą su teisinga raide, skaičiumi arba sudėties atsakymu – ir ten sustoja.
- Valdyti paprasta: laikyk pirštą ekrane, ir mašinytė važiuos ten link, arba paliesk namą – nuvažiuos pati. Kompiuteryje – rodyklės ir tarpas (pypsėti).
- Pristačius penkias dovanas aikštėje sušvinta didžioji eglė, o miestelis pasikeičia: žiemos naktis, žiemos rytas, šiaurės pašvaistė, rudens vakaras, vasaros naktis. Metą galima perjungti ir mygtuku.
- Režimas „Tiesiog važiuok“ – be užduočių: rink žvaigždutes, čiuožk ežero ledu, purtyk sniegą nuo eglių.
- Suklydus nieko neprarandi, o po kelių bandymų teisingą namą parodo šviesos stulpas.
- Telefone atsakymo kortelė („2 + 6 = 8“) nebenukerpama.

## 0.16.0

- Naujas privatus statistikos puslapis tėvams: kas žaidė, ką, kada ir kiek laiko, iš kurio įrenginio ir IP adreso; kurias raides ir skaičius painioja, ką jau moka; šachmatų ir šaškių rezultatai; kaip sklandžiai veikia žaidimai. Atidaromas tik namų tinkle ir tik su slaptažodžiu.
- **Kaip įjungti:** Home Assistant → Mokausi žaisdamas → Configuration → „Statistics password“, išsaugoti ir paleisti iš naujo. Tada atidaryti `http://<Home Assistant adresas>:8098`. Kol slaptažodžio nėra, nieko nekaupiama.
- Vaikų vardai niekur nesiunčiami – juos su žaidėjais susiejate patys tame puslapyje.
- 🏅 „Ką aš moku“ vaikams: išmoktos raidės ir skaičiai užsidega, sudėtis ir laikrodis auga nuo daigelio iki medžio, matosi savaitės dienos ir nugalėti varžovai. Klaidų ir palyginimų nėra.
- ⚙️ Naujas pasirinkimas „Priminti pailsėti“: po nustatyto laiko per dieną, baigus raundą, pasirodo švelnus priminimas (iš pradžių išjungta).

## 0.15.6

- Pataisytas mirgėjimas „Android“ telefonuose: telefono vaizdo lustas kartais vieną kadrą sudarkydavo lentą, kalvas ir gėles. Dabar žaidimus piešia procesorius, o lustas tik parodo gatavą vaizdą.
- Kamuoliukų traukinys ir kiti žaidimai juda sklandžiau; timpos taikinukas nebeįsijunginėja ir nebeišsijunginėja.

## 0.15.5

- Vardo tarimas: balsas dabar linksniuoja vardą pagal sakinį, kai ⚙️ įrašyta, kaip jį tarti (anksčiau visur sakydavo tą pačią formą). Naujas mygtukas „🔊 Išbandyti balsą“.

## 0.15.4

- Programos kodas perkeltas į privačią saugyklą. Žaidimai nepasikeitė.

## 0.15.3

- Programa Home Assistant įdiegiama iš paruošto atvaizdo – atnaujinimai greitesni. Žaidimai nepasikeitė.

## 0.15.2

- Telefonas: naujas meniu išdėstymas (viskas telpa, paveikslėliai nebenukirpti), visi žaidimai pritaikyti ir stačiam, ir gulsčiam ekranui.
- Pataisyta: žaidimai nebemirksi pasikeitus užduočiai; timpos taikinukas nebešokinėja tarp dviejų balionų.
- Parduotuvė: pirkėjas, pinigai ir prekės turi savo vietas – niekas nieko nebedengia, nuskenuotos prekės dingsta.
- Pataisyta: „Pasuk telefoną“ užsklanda likdavo ant visų kitų žaidimų; dabar rodoma tik kartą.

## 0.15.1

- Pataisyta: pirmą kartą atidarius naujame įrenginyje serveris atmesdavo dalį failų – trūkdavo paveikslėlių ir žaidimai neišsisaugodavo darbui be interneto.

## 0.15.0

- Nauja išvaizda: visi žaidimai gyvena viename spalvingame pasaulyje – besišypsanti saulė, vaivorykštė, kalvos, drugeliai. Prisilietus pažyra kibirkštys, uždirbtos žvaigždutės nuskrenda į langelį, laimėjus – konfeti.
- Naujas meniu: didelės kortelės ir pasauliai „Raidės“, „Skaičiai“, „Mąstyk“, „Dviese“.
- Naujas žaidimas „Šaškės“: varlytės prieš boružes. Šuoliukų galvosūkiai (4+), mažos šaškės, tikros šaškės ir žaidimas dviese.
- „Šachmatai“ sukurti iš naujo: figūros su veidukais, žvaigždžių kelias su medžiais ir karūnomis, „Šachas ir matas“ galvosūkiai, tikri šachmatai prieš gyvūnėlį arba dviese.
- Šachmatuose ir šaškėse – keturi varžovai (Viščiukas, Kiškis, Lapė, Pelėda), užuomina 💡, ėjimo atšaukimas ↩️ ir taurės 🏆.
- Staigmenos kiaušiniai nebepertraukia žaidimo: jie laukia lizde meniu. Kiaušinis – kas 30 žvaigždžių (buvo kas 5), tėvai dažnumą gali pakeisti ⚙️.
- Timpa daug lengvesnė: taikinukas pats prilimpa prie artimiausio baliono, galima ir tiesiog paliesti balioną. Kiti balionai kelio nebeužstoja.
- „Kas greitesnis?“ – lenktynių takas iki finišo.
- Balionai kyla atskirai ir mažiau dengia vienas kitą; palietus susidengusius sprogsta teisingas.
- Pataisyta: „Kur daugiau?“ užstrigdavo po pirmo atsakymo.
- Pataisyta: parduotuvėje suma galėjo viršyti pirkėjo pinigus ir žaidimo nebuvo galima užbaigti.
- Pataisyta: mažiesiems kartais buvo prašoma skaičiaus, kurio ekrane nėra (varlytė, timpa, patranka).
- Pataisyta: balionuose ir vaisiuose greitai liečiant užduotis pasikeisdavo du kartus; „Kas greitesnis?“ rodė senus vardus; pasukus planšetę dingdavo nuspalvinta raidė.

## 0.14.0

- Naujas žaidimas „Parduotuvė“ (6+): kasos aparatas su klaviatūra – nuskenuok prekes (kiekis × kaina), įvesk bendrą sumą, pirkėjas moka kortele arba grynaisiais, o tu įvedi grąžą.
- Kamuoliukų traukinys: takelio gale dabar duobė (vietoj ištempto namelio), kuri raudonai švyti, kai grandinė arti.

## 0.13.0

- Naujas žaidimas „Kamuoliukų traukinys“ (kaip „Zuma“): varlytė šaudo kamuoliukus su raidėmis ar skaičiais – trys vienodi iš eilės sprogsta. Kamuoliukai švyti, rieda, takelis spalvingas.
- Pinigėliai: naujas režimas „Aš – kasininkas“ – nuskenuok prekes (pyp!), kasa sudeda sumą, pirkėjas sumoka, o tu atiduodi grąžą. Sudėtingumas pagal amžių.
- Ryškūs jaustukai: visi paveikslėliai dabar vektoriniai (Twemoji), todėl aiškūs bet kokio dydžio ir vienodi visuose įrenginiuose.
- Švytėjimo efektai ir šviesos žiedai.

## 0.12.0

- Raidžių tetris: kartais reikia sudėlioti savo vardą (iš tėvų nustatymų) – mokomės parašyti savo vardą.
- Skaičiuok: naujas režimas „Kur daugiau?“ – palygink dvi grupes (daugiau, mažiau ar po lygiai). Suklydus balsas suskaičiuoja abi grupes.
- Nauja saugykla su angliškais pavadinimais ir švaria istorija.

## 0.11.0

- Užduotys per asociacijas: pusė užduočių – per paveikslėlį (🦆 „?ntis“ – kokia pirmoji raidė? 🍎🍎🍎 – kiek?), pusė – tikra raidė ar skaičius. Taip yra patrankoje, timpoje, balionuose, varlytėje ir puodeliuose.
- Teisingai atsakius – didelė raidė ar skaičius su paveikslėliu ir žodžiu (A 🦆 antis, 2 + 3 = 5).
- Suklydus balsas paaiškina ryšį („Čia bė. Antis – a, a, antis!“).
- ⚙️ Amžius kiekvienam vaikui: mažiesiems daugiau paveikslėlių, skaičiai iki 5 ir užuomina po pirmos klaidos; vyresniems – daugiau raidžių ir skaitmenų bei sudėtingesnės užduotys. Tinkami režimai pažymėti ⭐ „Tau“.

## 0.10.1

- Privatumas: programoje nebėra vaikų vardų. Numatytieji žaidėjai – 🦁 Liūtukas ir 🐻 Meškiukas.
- ⚙️ Tėvams (už suaugusiųjų klausimo): savi vardai ir gyvūnėliai, linksniai pasiūlomi automatiškai, galima įrašyti, kaip vardą tarti. Vardai saugomi tik šioje naršyklėje.
- „Pradėti iš naujo“ – kiekvienam žaidėjui atskirai išvalo žvaigždes ir lipdukus.
- Ankstesnė pažanga (žvaigždės, lipdukai) perkeliama automatiškai.

## 0.10.0

- Du nauji žaidimai: 🍉 „Vaisių ninja“ (pjauk vaisius, kurie prasideda nurodyta raide, arba suskaičiuok kekes) ir 🎯 „Timpa“ (pataikyk timpa į balioną su reikiama raide ar skaičiumi).
- Keičiamos scenos: po kiekvieno lygio diena virsta saulėlydžiu, žvaigždėta naktimi, žiema su sniegu ir ruduo.
- Varlytė lengvesnė ir linksmesnė: lipnus liežuvis pagauna saldainį iš toli, švytinti virvutė su ✂️ rodo, kada kirpti, varlytė šokinėja su širdelėmis.
- Aiški užduotis: didelė kortelė ekrano viduryje rodo skaičių su taškeliais, raidę su paveikslėliu ir sudėtį taškelių grupėmis.
- 👫 „Abu kartu“: du vaikai žaidžia paeiliui viename įrenginyje („Dabar Meškiuko eilė!“), kiekvienas gauna savo žvaigždes ir lipdukus.

## 0.9.0

- Naujas žaidimas „Spalvink raidę“: didelė raidė ar skaičius, spalvinama pirštu (dažai lieka raidės viduje), 8 spalvos ir vaivorykštės teptukas. Nuspalvinus raidė ištariama su žodžiu („A – antis!“).
- Patranka: įvairesni bokštai (piramidė, pilis, laiptai, siena, dvynės piramidės) ir daiktai (dėžės, statinės, skardinės, buteliai, dovanos).

## 0.8.1

- Spalvų maišymas: pasirinkus teisingą atsakymą, rezultatas dabar nusidažo, parodo spalvos pavadinimą, o pasirinktas mygtukas paryškinamas.

## 0.8.0

- Staigmenų kiaušiniai: kas 5 žvaigždes kiaušinis, kurį reikia tris kartus paliesti, kad atsivertų naujas lipdukas.
- 📒 Lipdukų albumas: 34 gyvūnėliai ir mašinos su pavadinimais. Kiekvienas žaidėjas turi savo albumą.
- Draugas kampe: žaidėjo gyvūnėlis (🦁 ar 🐻) „kalba“ burbulu, šokinėja iš džiaugsmo ir susimąsto po klaidos.
- 🎵 Švelni fono muzika (įjungiama ir išjungiama).
- Naujų žaidimų ženkliukai „NAUJA!“.

## 0.7.0

Keturi nauji žaidimai:
- 🃏 Atminties kortelės: poros paveikslėlis–paveikslėlis, raidė–paveikslėlis, skaičius–taškeliai. Kortelės apsiverčia 3D ir yra ištariamos balsu.
- 🎨 Spalvos: „Paliesk raudoną balioną!“, o vyresniems – spalvų maišymas (geltona + mėlyna = žalia).
- 🕐 Laikrodis: nustatyk laiką paliesdamas skaičių („Trečia valanda“, „Pusė ketvirtos“) arba perskaityk, kiek valandų.
- 💶 Pinigėliai: sumokėk tiksliai eurų monetomis ir banknotais (iki 5 € arba iki 20 €).

## 0.6.1

- Saugumas: užklausų ribojimas pagal lankytoją (apsauga nuo srauto) ir papildomos izoliacijos antraštės.

## 0.6.0

- Patranka: naujas režimas „Griauk bokštą!“ – sviedinys susprogdina dėžes, jos lekia į visas puses, o balsas skaičiuoja, kiek nukrito.
- Daugiau ir įvairesnių pagyrimų: už seriją („Trys iš eilės! Tu nesustabdomas!“), už pastangas po klaidos („Pavyko! Tu nepasidavei!“), švelnesni raginimai bandyti dar.
- Patranka nuleista žemiau, kad neužstotų bokšto.

## 0.5.0

- Modernesnė išvaizda: naujas apvalus šriftas su visomis lietuviškomis raidėmis, blizgios žaidimų plytelės su ikonėle ir aprašu, stiklinė viršutinė juosta.
- Žaidėjų pasirinkimas – aiškios kortelės su gyvūnėliu ir žvaigždėmis.

## 0.4.1

- Balionai: saulėtas peizažas su kalvomis, saule ir debesimis, o dangus pilnas balionų iš karto.
- Skaičiuok: daiktai ant medinio padėklo, o spalvoti atsakymų mygtukai su taškeliais (skaičius ir kiekis kartu).
- Kas greitesnis?: kiekvieno žaidėjo spalva, gyvūnėlis ir vardas, ryškūs mygtukai.

## 0.4.0

- Naujas žaidimas „Varlytė“ (kaip „Cut the Rope“): perkirpk virvutę ir pamaitink varlytę. Galima rinkti žvaigždutes (jos skaičiuojamos balsu) arba ieškoti raidės, skaičiaus ar atsakymo.
- Ieškoma raidė ar skaičius dabar rodomas dideliu šokinėjančiu ženkliuku viršuje.
- Pataikius ne ten, balsas pakartoja, ko ieškom. Po dviejų klaidų teisingas atsakymas ima švytėti.
- Pritaikyta telefonui: meniu po dvi korteles, viskas pasiekiama, o tetris stačiame ekrane rodo žodį virš lentos.
- Platiems žaidimams telefone siūloma pasukti telefoną gulsčiai.

## 0.3.0

- „Raidžių tetris“ dabar 3D: blizgūs kubeliai su raidėmis ir skaičiais, nusileidimo šešėlis, išsprogstančios eilės.
- Šalia lentos – paveikslėlis ir dėliojamas žodis, abėcėlės juosta arba skaičiavimo taškai su skaičiaus žodžiu.

## 0.2.1

- Autobusai stotelėje atidaro stogą: keleiviai įlipa ir susėda viduje ant sėdynių, o ne ant stogo.

## 0.2.0

- Tikra 3D grafika: „Autobusų stotelė“ dabar yra miestelis su keliu, medžiais, keleivių minia ir autobusais su ratais ir žibintais.
- „Patranka“ dabar yra 3D dykuma: dėžių bokštas, kurį numuši sviediniu.
- Šiltesni, vaikams draugiškesni sakiniai ir įvairesni pagyrimai.
- Natūraliau skamba planšetės balsas, ir jau galima įdėti iš anksto įrašytus garsus.

## 0.1.1

- Jei žaidimai nepasileidžia, ekrane parodomas aiškus pranešimas ir naršyklės versija, o ne tuščias ekranas.
- Programėlės aprašas siunčiamas su teisingu tipu.

## 0.1.0

Pirmoji versija patikrinimui.

- Septyni žaidimai: Raidžių tetris, Patranka (dėžių bokštas ir kamuoliukai į puodelį), Balionai, Autobusų stotelė, Skaičiuok, Šachmatukai, Kas greitesnis?
- Žaidimai dviese: balionų lenktynės, pėstininkų karas, „Kas greitesnis?“.
- Pasisveikinimai ir žvaigždės kiekvienam žaidėjui.
- Veikia be interneto (įdiegus kaip programėlę planšetėje).
