# Formuleringer: vendinger, ordvalg og før/efter

Vendingerne er taget fra kildedokumenterne. Egennavne er erstattet med "vi",
"organisationen" eller en rolle. "Før"-teksterne er konstruerede.

## Faste vendinger

### Åbne et afsnit

- "X er den måde, vi … på, så …"
- "To regelsæt styrer arbejdet."
- "Planen bygger på tre ting."
- "En model går gennem ni faser fra data intake til udfasning."
- "Hver model går gennem de samme fire trin, hver gang."
- "Tommelfingerreglen er enkel:"
- "I etape 1 findes alle trin, men mennesker udfører dem."

### Sige, hvem der gør hvad

- "PO ejer data, model og applikation og er fagansvarlig."
- "PO foreslår, Infosec godkender."
- "Infosec er den uafhængige kontrol."
- "PO klassificerer først og godkender til sidst."
- "Planlægger leverancen. Godkender ikke selv."
- "Mennesker beslutter. Platformen kan stoppe en model, men ikke sætte den i drift."
- "Der står altid et navn på godkendelsen."

### Sige, hvad læseren får

- "Det leverer vi" / "Det afløfter vi" / "Det får vi ud af det"
- "Det kan vi efter etapen:" / "Det kan vi ikke endnu:"
- "Fra ultimo januar 2027 kan vi dokumentere, hvad en model bygger på."
- "En model, der ikke består prøven, kommer ikke i brug."
- "Ingen model går videre uden den godkendelse, der står i tabellen."

### Sige grænser og forbehold

- "Planen når et acceptabelt niveau, ikke et perfekt."
- "Datoerne er skøn." / "Timerne er skøn."
- "Indplaceringerne er foreløbige. Infosec bekræfter dem i januar 2027."
- "Der er ingen aftalte svartider og ingen vagt."
- "Alarmer tages efter bedste evne inden for almindelig arbejdstid."
- "Én person er en sårbarhed: ved sygdom står arbejdet stille."
- "Udgifter til maskinkraft og værktøjer er ikke med."
- "Hvordan output produceres, afklares senere."
- "Resten af forløbet i tegningen er et forslag."
- "Det er fravalgt og ikke med i planen."
- "Hele planen hænger på den."

### Sige status

- "På plads:" / "Ikke på plads endnu:"
- "Det er begyndt og er klar i maj."
- "Seks punkter står åbne eller delvist åbne. De har alle en ejer og en frist."
- "Planen dækker 17 af 22. De fem, der mangler, er automatik og bredde."
- "Punkt 1 og 2 afklares først, fordi de afgør, om punkt 3 bliver aktuelt."

### Sige rækkefølge og betingelse

- "Applikationen går først i produktion, når både modellen og applikationen er godkendt."
- "Et datasæt må først lægges på platformen, når datasætkortet er godkendt."
- "Passer ingen model til formålet, går ønsket til PO som et nyt behov."
- "Gentræning starter forfra i fase 1 og passerer alle streger igen."
- "Hver etape afsluttes med en gate, før den næste begynder."

### Forklare en figur eller tabel

- "Figur 1. Hoveddokumentet øverst, fem bilag under og en kort udgave ved siden af."
- "Den røde linje er datoen, hvor kravene gælder."
- "Hver bane er en rolle, og tiden går oppefra og ned."
- "Højden viser, hvor mange krav der gælder. Den viser ikke, hvor meget arbejde kravene koster."
- "Kolonnen 'Bygger på' viser, hvilket krav der producerer beviset."
- "'–' betyder, at outputtet laves manuelt."

### Henvise og vejlede

- "**Læs mere:** Bilag 3 har principperne, godkendelserne og begreberne."
- "Kort her. Foldet ud i bilag 1."
- "Det, der står her, gælder, og bilagene folder det ud."
- "Afsnit 1 har beslutningerne. Afsnit 3 tager én fase ad gangen."
- "**Til:** Alle, der indgår i arbejdet, og især projektledere og leverandører."

### Indstille og beslutte

- "Direktionen bedes godkende, hvordan …"
- "Indholdet er aftalt mellem …"
- "Det indstilles, at direktionen godkender,"
  efterfulgt af punkter, der hver begynder med "at".
- "Direktionen får status ultimo januar 2027."
- Beslutningsliste: "**Roller.** PO ejer data, model og applikation."

## Ordvalg

| Skriv | I stedet for |
|---|---|
| om, for, til | i forhold til, i relation til, vedrørende |
| for at, så | med henblik på |
| hvis | såfremt, i tilfælde af at |
| så, derfor | således, følgelig |
| også | endvidere, ligeledes |
| se afsnit 3, efter art. 50 | jf. |
| vi, teamet, PO | man |
| bruge | anvende, benytte, gøre brug af |
| lave | udarbejde (når det ikke er en formel leverance) |
| vise | synliggøre, illustrere |
| gælder fra | træder i kraft pr. |
| klar, færdig, på plads | implementeret, etableret |
| i hånden | manuelt (i den korte udgave) |
| sige ja til | godkende (i den korte udgave) |
| holde øje med | monitorere, overvåge (i den korte udgave) |
| maskinkraft | compute (til ikke-teknikere) |
| hængeparti | udestående problemstilling |
| regnestykke | ressourceestimat |
| skøn | estimat |
| falder mellem to stole | uklar ansvarsplacering |
| ingen afløser | manglende redundans på ressourcesiden |
| når ikke tærsklen | lever ikke op til de fastsatte kvalitetskrav |
| hver, pr. | per, for hver enkelt |

Forkortelser som "f.eks.", "ca.", "pr." og "art." er i orden. Brug "bl.a.",
"dvs." og "evt." sparsomt.

## Før og efter

### Formål i et notat

**Før:** Formålet med nærværende notat er at forelægge direktionen et oplæg
med henblik på godkendelse af den fremadrettede proces for udvikling og
drift af modeller.

**Efter:** Direktionen bedes godkende, hvordan vi bygger, godkender, driver
og udfaser modeller.

### Begrundelse og frist

**Før:** Det skal bemærkes, at der i forhold til den kommende regulering vil
være behov for, at dokumentationen løbende tilvejebringes, idet den ikke
efterfølgende vil kunne rekonstrueres.

**Efter:** Kravene gælder fra 2. december 2027. Et tilsyn vil spørge, hvad en
model bygger på, og hvem der har godkendt den. Det kan ikke dokumenteres
bagefter.

### Forbehold

**Før:** Planen er behæftet med en vis usikkerhed, da den forudsætter en
begrænset ressourceallokering, ligesom driftsmæssige omkostninger ikke er
medregnet.

**Efter:** Planen bruger 1.040 timer af én ressource uden afløser. Udgifter
til maskinkraft og værktøjer er ikke med.

### Ansvar

**Før:** Ejerskabet til løsningen er placeret hos produktejeren, hvilket
indebærer, at denne forestår godkendelse, mens den uafhængige kontrol
varetages af informationssikkerhed.

**Efter:** PO ejer hele løsningen og godkender dermed sit eget arbejde.
Infosec er den uafhængige kontrol.

### Åbne punkter

**Før:** Der udestår fortsat en række afklaringer, som der vil blive fulgt
op på snarest muligt.

**Efter:** Seks punkter er åbne. Hver har en ejer og en frist.

| Åbent punkt | Ejer | Frist |
|---|---|---|
| Klassificering af de tre løsninger | Infosec | Januar 2027 |
| Opbevaringstid for logs | Ikke udpeget | Før 2. december 2027 |

### Samme indhold til to læsere

**Bilag:** Navngiven godkendelse før drift i produktion.

**Kort udgave:** Der står altid et navn på godkendelsen.

**Bilag:** Modelvægte, der ikke når tærsklen, går ikke videre til fase 6.

**Kort udgave:** En model, der ikke består prøven, kommer ikke i brug.

### Tabelcelle

**Før:** Projektlederen har ansvaret for at planlægge leverancen på en sådan
måde, at godkendelserne kan nås rettidigt, men har ikke selv
godkendelseskompetence.

**Efter:** Planlægger leverancen, så godkendelserne nås til tiden. Godkender
ikke selv
