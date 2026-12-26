<p align="center"><img src="docs/images/banner.png" alt="Headroom" width="100%"></p>
<p align="center"><b>Find de grafikindstillinger i iRacing, der giver den mest rolige kørsel på <i>din</i> pc.</b></p>
<p align="center"><a href="README.md">English</a> · Dansk</p>

<p align="center"><img src="docs/images/features.png" alt="Highlights" width="100%"></p>

<p align="center"><img src="docs/images/demo.gif" alt="Demo" width="860"><br><sub>Headroom under måling i demotilstand: live tal, plan og hvor billedhastigheden dykker. (Eksempeldata.)</sub></p>

Headroom kører korte, ens testrunder, måler hver eneste frame med Intel PresentMon og viser, hvilke grafikindstillinger der koster mest CPU-tid, GPU-tid og ro i billedet. Bagefter kan du bruge det råderum, du har, på det, du selv synes er vigtigt, og ikke mere.

Programmet gætter ikke ud fra en tabel med "de bedste indstillinger". Alt kommer fra målinger på din egen maskine. Derfor virker det lige så godt med en stærk CPU og et svagt grafikkort som omvendt, på én skærm, tre skærme eller i VR.

## Det kan Headroom

- **Måler i stedet for at gætte.** Billedtider fra PresentMon, og støjen mellem to kørsler måles, så små forskelle ikke tages for rigtige.
- **Ens tests hver gang.** Samme bil, bane og vejr. Kør live, eller lad Headroom starte et replay for dig.
- **Skruer op, ikke kun ned.** Målet er en CPU- og GPU-belastning, du selv vælger (fx omkring 90 %), så uudnyttet kraft bruges på pænere grafik.
- **Dine prioriteter.** *What matters most?* Én prik i en trekant (Smoothness, Awareness, Detail) bestemmer, hvad Headroom beskytter, og hvad den må give køb på.
- **Live grafer under målingen.** Hvor dine billeder lander, og hvor lang tid CPU og GPU bruger pr. billede, tegnet live mod dit udgangspunkt. Banekortet og graferne er på samme skærm, og du klikker på en af dem for at gøre den stor.
- **Tre måder at vælge på.** Efter målingerne vælger du, hvad der skal ændres, som Quick pick (Safe, Balanced eller Max smooth), Guided (ét ja eller nej ad gangen) eller hele listen. Graferne følger dit valg, og Headroom husker det.
- **Se hvor langt du er.** Mens Headroom måler, viser siden tid tilbage med store tal, hvilken test der kører lige nu, og de syv trin som én bjælke med et lille felt for hver måling.
- **Talte forklaringer.** En lille højttalerknap ved hver overskrift: tryk, så forklarer en stemme med få ord, hvad den del gør, også for tallene over banekortet (forklaringerne er på engelsk).
- **Hak bliver vist, ikke skjult.** Et banekort viser, hvor på runden billedhastigheden dykker, og hvor der er hak.
- **What it costs.** En tabel over, hvad hver indstilling koster i CPU-tid, GPU-tid og 1 % low, bygget op af alle dine tests.
- **Lærer af din egen pc.** Tidligere tests styrer rækkefølgen af de næste, og Headroom opdager, når din hardware eller dine drivere ændrer sig.
- **Trygt.** Din indstillingsfil sikkerhedskopieres, før noget ændres. Du vælger selv, hvad der anvendes, og alt kan fortrydes.
- **Skærme og VR.** Én skærm, tre skærme og OpenXR-VR.

## Sådan virker det

1. **Set up** – vælg, hvordan du kører, hvor mange omgange hver måling varer (1, 2 eller 3), hvad der er vigtigst for dig, og hvor grundig testen skal være.
2. **Measure** – Headroom kører runderne og ændrer én indstilling ad gangen.
3. **Choose what to apply** – du får et forslag til ændringer og ser, hvad hver giver og koster.
4. **What Headroom found** – det målte resultat med en farve (grøn: målet er nået, gul: tæt på, rød: under halvdelen af din skærmfrekvens). Sæt flueben ved de ændringer, du vil have, og anvend dem. Dine oprindelige indstillinger ligger stadig i sikkerhedskopi.
5. **Check by driving** – kør én runde med dine oprindelige indstillinger og én med Headrooms, så du selv kan mærke forskellen. Headroom ser selv, når du sidder i bilen.
6. **Final report** – den færdige før-og-efter. Behold Headrooms indstillinger, eller gå tilbage til dine egne.

<p align="center"><img src="docs/images/measuring.png" alt="Måling: live tal og kort over, hvor billedhastigheden dykker" width="900"><br><sub>Under målingen: live tal, planen og et kort over, hvor på runden billedhastigheden dykker. (Eksempeldata.)</sub></p>

<p align="center"><img src="docs/images/costs.png" alt="What it costs" width="900"><br><sub>What it costs: prisen for hver indstilling. (Eksempeldata.)</sub></p>

<p align="center"><img src="docs/images/history.png" alt="Historik" width="900"><br><sub>History: alle tests gemmes, og Headroom fortæller, hvor meget hver tæller med i nye råd. (Eksempeldata.)</sub></p>

## Krav

- Windows 10 eller 11 (64-bit)
- iRacing, kørt mindst én gang på pc'en
- [Intel PresentMon](https://github.com/GameTechDev/PresentMon/releases) (den nyeste installer, der ender på `.msi`)
- Microsoft WebView2 (med i Windows 11 og de fleste Windows 10; Headroom tilbyder at hente det, hvis det mangler)

## Installation

1. Installer Intel PresentMon.
2. Hent `Setup.exe` fra den nyeste udgivelse under [Releases](../../releases/latest).
3. Kør `Setup.exe`, vælg mappe og genveje, og tryk *Install*. Den installeres kun for din bruger og kræver ikke administrator.

> **Advarsler fra Windows.** Headroom er nyt og endnu ikke kodesigneret, så Windows SmartScreen kan vise en blå skærm: "Windows beskyttede din pc". Vælg *Flere oplysninger* og derefter *Kør alligevel*. Blokerer Windows Sikkerhed filen, så sammenlign filens SHA-256 med den, der står i udgivelsesteksten. Kildekoden ligger her i repoet.

## Første gang

Headroom åbner i sit eget vindue og fører dig gennem *Check your machine*. Alt skal være grønt, før du starter.

Er **Permission to measure** rød, så tryk *Grant access*, svar *Ja*, og log ud af Windows og ind igen. Windows lader kun administratorer og medlemmer af gruppen *Performance Log Users* læse billedtider, og uden det kan PresentMon ikke måle. Knappen tilføjer din bruger til den gruppe og ændrer intet andet. Afinstallationen fjerner den igen.

**Hvad tilladelsen er, og hvad den ikke er.** *Performance Log Users* er en standardgruppe i Windows, lavet til programmer, der måler ydelse. Som medlem må din bruger læse billedfrekvens-data på denne pc, ikke mere. Den gør dig ikke til administrator, giver ikke adgang til dine filer, adgangskoder, kamera, mikrofon eller internet, og ændrer ikke iRacing, Windows eller dit antivirus. Den gælder din bruger på den ene pc og virker først, når du har logget ud og ind igen.

Tryk *Run test measurement*. Headroom åbner et lille testvindue og måler på det, så du ved, at hele kæden virker, før du bruger tid på en rigtig test.

## Sådan kører du en test

- Vælg, hvad der er vigtigst, i trekanten, hvor lang hver måling er (1, 2 eller 3 omgange), og hvor grundig testen skal være.
- Vælg måden at måle på: kør hver test selv, start replayet selv, eller lad Headroom starte replayet (automatisk).
- Brug samme bil, bane, vejr og startplads hver gang.
- Når stemmen siger, at den er færdig, forlader du løbet. Headroom lægger dine indstillinger tilbage og viser resultatet.
- For hver anbefalet ændring vælger du at beholde den eller skrue den ned. Headroom måler derefter kombinationen.
- *Thorough* er maksimum: alle indstillinger i din iRacing-fil, som Headroom kender, og op til 60 minutters finjustering.
- Hvert trin i menuen har en højttalerknap, der forklarer trinnet med en kort indtalt besked (lydene hentes første gang, du bruger dem).
- Headroom skal bruge en nyere Intel PresentMon (version 2 eller nyere). Er din for gammel, stopper Headroom testen, siger det, og lader dig fortsætte, når du har opdateret PresentMon.

Efter en test ligger der en HTML-rapport med grafer og en fil, `FOR-CLAUDE.md`, i resultatmappen (`Dokumenter\Headroom\sessions`). Træk filen ind i en samtale med Claude eller en anden assistent, hvis du vil have hjælp til at læse tallene.

## Dine indstillinger er sikre

- Der tages en kopi af din indstillingsfil, før noget ændres. Du kan navngive kopierne, vælge mappe og lægge en tilbage.
- Kun de linjer, testen handler om, ændres. Resten af filen er urørt.
- Lukker du Headroom midt i en test, lægges din fil tilbage ved næste start.
- *Apply* tager endnu en kopi først, og *Undo* lægger den tilbage.

## Privatliv

Headroom arbejder på din pc. Det sender intet nogen steder hen, medmindre du selv slår den valgfri telefonbesked til (slået fra som standard), som kun sender resultatet af en test: ingen hardware og ingen filnavne. Der er ingen konto, ingen licensnøgle og ingen sporing i denne version.

## Fejlfinding

| Problem | Prøv dette |
| --- | --- |
| "Headroom could not start its engine" | Installer igen. Sker det stadig, så se i Windows Sikkerhed → Beskyttelseshistorik, om en fil er blokeret, og skriv navnet på trusselen. |
| PresentMon findes ikke | Installer PresentMon fra linket ovenfor, og tryk *Check again*. |
| "Permission to measure" er rød | Tryk *Grant access*, og log så ud og ind igen. |
| Ingen billeddata | Sørg for, at iRacing kører i samme Windows-session, og tryk *Run test measurement* for at tjekke kæden. |

Tryk **Save problem report** i menuen til venstre for at samle logfilerne i én zip-fil, du kan sende.

## Afinstallation

*Indstillinger → Apps → Installerede apps → Headroom → Afinstaller*, eller *Afinstaller Headroom* i startmenuen. Det fjerner også tilladelsen til at måle.

## Ikke tilknyttet

Headroom er et uafhængigt værktøj. iRacing er et varemærke tilhørende iRacing.com Motorsport Simulations, og Intel og PresentMon tilhører Intel. Ingen af dem har noget med dette projekt at gøre. Headroom ændrer kun dine egne grafikindstillinger. Det simulerer ikke museklik i simulatoren, men styrer iRacings menu ud fra knappernes navne, og i VR kan det trykke på én tast, du selv vælger, til *Recenter VR View*.

## Licens

Gratis til personlig brug. Ophavsret © Anders Daniel Rasmussen, alle rettigheder forbeholdt: Headroom må ikke videredistribueres, sælges eller ændres uden tilladelse. En betalt udgave kan komme senere.
