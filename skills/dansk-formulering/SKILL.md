---
name: dansk-formulering
description: >-
  Write or tighten Danish documents for human readers in short, precise
  wording: notater, indstillinger, beslutningsoplæg, resuméer, planer, bilag,
  håndbøger and status to management. Use when Danish text must be short,
  concrete and decision-ready, or when a draft reads as long, vague or
  bureaucratic. Triggers: kort og præcist, stram teksten, skriv notat,
  indstilling til direktionen, kort fortalt, resumé, beslutningsoplæg,
  skriv bilag, dansk formulering, kancellisprog.
  Not for instructions to agents, error messages or prompts (use asd-std100),
  and not for creative or marketing copy.
metadata:
  version: 0.1.0
---

> **Skill loaded:** when you load this skill, announce it to the user as `✂️ dansk-formulering`.

# Kort og præcis dansk formulering

Skriv dansk, som en travl læser forstår ved første læsning og kan beslutte ud fra.
Korte sætninger, hverdagsord, konkrete tal, navngivet ansvar og ærlige forbehold.

Reglerne er udledt af et sæt danske styringsdokumenter: et notat til en
direktion, en ensides kort udgave, et hoveddokument og fem bilag.
Eksemplerne er anonymiseret. Mønstrene er uændrede.

Brug `asd-std100` til tekst, som en agent eller et værktøj skal fortolke.
Brug denne færdighed til tekst, som mennesker skal læse og handle på.

## Sætninger

- **Én oplysning pr. sætning.** Sigt efter 10–15 ord. Kilderne har en median
  på 13 ord, og 8 af 10 sætninger er på højst 20. Del en sætning over 25 ord,
  medmindre den er en opremsning.
- **Subjekt og verbum først, i nutid.** "PO ejer data, model og applikation."
  Ikke "Det er PO, der vil have ejerskabet af …".
- **Verber frem for navneord.** "Vi bygger, afprøver, godkender og holder øje
  med modellerne." Ikke "udvikling, afprøvning og godkendelse af modeller".
- **Aktiv, når ansvaret tæller.** "PO godkender." Passiv, når aktøren er
  ligegyldig: "Maskinkraft bestilles som en sag."
- **Kort sætning efter lang.** Lad pointen stå alene: "Det kan ikke
  dokumenteres bagefter." "Den går begge veje." "Datoerne er skøn."
- **Kontrast i samme sætning.** "Planen når et acceptabelt niveau, ikke et
  perfekt." "Testen dækker hele applikationen, ikke kun modellen."
- **Begrundelse med "så", "fordi" eller "når".** "PO ejer hele løsningen, så
  ansvaret ikke falder mellem tre stole."
- **Kolon folder ud.** "Der er ingen vagt: alarmer tages efter bedste evne i
  arbejdstiden." Brug ikke semikolon, tankestreg som indskud eller parenteser
  med hele sætninger.
- **Ens form til ens indhold.** "Etape 1 er færdig, når … Etape 2 er færdig,
  når …" "Fra januar kan vi … Fra maj kan vi …"

## Ord

- **Hverdagsord, når de er lige så præcise.** "sige ja til", "holde øje med",
  "på plads", "i hånden", "hængeparti", "regnestykke", "slå til".
- **Bevar fagord, som læseren bruger.** Forklar resten én gang i en ordliste
  med kolonnerne Begreb og Betydning.
- **Samme ord for samme ting.** Vælg ét ord, og hold det. Hvis to ord ligner
  hinanden, så definér forskellen: "Fase: et trin i livscyklussen. Etape: et
  trin i indfasningen."
- **Ingen kancellisprog.** Kilderne bruger ikke "i forhold til", "med henblik
  på", "såfremt", "således", "vedrørende", "jf." eller "man".
  Se erstatninger i [formuleringer](references/formuleringer.md).
- **Ingen forstærkere og salgsord.** Stryg "meget", "særdeles", "robust",
  "fokus på", "sikre, at" uden indhold. Skriv, hvad der sker.
- **"Vi" i den korte udgave, organisationens navn i det formelle.**
  Tiltal en rolle direkte, når den skal gøre noget: "Sæt tid af i teamet."

## Tal, datoer og omfang

- **Tæl, og sig tallet først.** "To regelsæt styrer arbejdet." "Seks punkter
  er åbne." "Planen dækker 17 af 22." Opremsningen kommer bagefter.
- **Dato frem for "snart".** "Ultimo januar 2027", "medio december 2027",
  "fra 2. december 2027", "godt tre måneder før fristen".
- **Enhed og grundlag med.** "240 timer, ca. 2 måneder." "1.040 af årets
  ca. 1.300 effektive timer."
- **Sig, hvad tallet ikke dækker.** "Regnestykket dækker kun platformen. Det
  dækker ikke: …"

## Status, forbehold og grænser

Skriv usikkerhed og mangler lige ud. Ét ord er nok, hvis det er det rigtige.

- **Faste statusord:** Besluttet, Forslag, Ønske, Uafklaret, Åbent, Dækket,
  Delvist, Fravalgt, Ikke med, Ikke udpeget, Ikke fastlagt, Afklares senere.
  Brug dem ens i hele dokumentet. Ved "Delvist" står manglen efter kolon:
  "Delvist: opbevaringstid mangler".
- **Grad af sikkerhed:** "foreløbig", "formentlig", "sandsynligvis", "skøn".
  Sig, hvem der bekræfter, og hvornår.
- **Sig, hvad teksten er.** "Principperne er et forslag og skal afstemmes med
  teamene." "Kortlægningen er ikke en juridisk vurdering."
- **Definér ord, der kan overfortolkes.** "'Dækket' betyder, at der findes et
  krav. Det betyder ikke, at kravet er opfyldt for en konkret løsning."
- **Skriv fravalget.** "Selvbetjening er fravalgt." "Ikke med i planen: …"
  "Det kan vi ikke endnu: …"
- **Ejer og frist på alt åbent.** "Hver har en ejer og en frist." Mangler
  ejeren, så skriv "Ikke udpeget".
- **Færdig er et kriterie.** "Etape 2 er færdig, når en ændring ikke kan nå
  produktion uden at bestå evalueringen."

Et forbehold er information. Stryg det ikke for at spare ord, og gør ikke
"sandsynligvis" til "er". "Skal", "bør", "kan" og "må" betyder hver sit.

## Struktur

- **Overskrifter siger, hvad læseren får.** "Det leverer vi", "Det får vi ud
  af det", "Hvem gør hvad?", "Baggrund: hvorfor nu", "Ikke afklaret endnu",
  "Det skal du huske". Ikke "Introduktion" og "Overvejelser".
- **Start hvert afsnit med konklusionen.** Én til tre sætninger, derefter
  tabel, figur eller punkter.
- **Punkter med fed nøgle.** Et stikord eller en hel påstand med punktum,
  derefter én til to sætninger: "**Kravene har en dato.** Højrisikokravene
  gælder fra 2. december 2027."
- **Tabelceller i telegramstil.** Verbum først, intet subjekt, intet
  slutpunktum: "Planlægger leverancen, så godkendelserne nås til tiden.
  Godkender ikke selv". Korte kolonnenavne: Ejer, Frist, Status, Færdig.
- **Figurtekst er en pointe, ikke en titel.** "Figur 2. Tre lag: nogen
  beslutter, nogen bygger, og nogen driver."
- **Læsevejledning øverst i lange dokumenter** under "Kort fortalt":
  "**Til:** …", "**Det får du:** …", "**Sådan læses bilaget:** Afsnit 1 har
  principperne. Afsnit 3 tager én fase ad gangen."
- **Ét dokument bestemmer.** "Det, der står her, gælder, og bilagene folder
  det ud." Henvis med "**Læs mere:** Bilag 3 har …" i stedet for at gentage.

## Tilpas til læseren

| Læser | Form | Kendetegn |
|---|---|---|
| Direktion | Notat på én side | Formål, Baggrund, Det leverer vi, Forudsætninger, Indstilling. "Det indstilles, at direktionen godkender, at …" |
| Alle uden forkundskaber | Kort fortalt på én side | Spørgsmål som overskrifter, "vi", ingen forkortelser, eksempler frem for begreber |
| Beslutningstagere og fagfolk | Hoveddokument | Resumé, gevinster, roller, overblik, "Besluttet" til sidst |
| Dem, der udfører | Bilag og drejebøger | Krav i tabeller med ID, status og ejer. Direkte tiltale pr. rolle |

Samme indhold, forskellig tæthed. Den korte udgave skriver "hvem der har sagt
ja til den". Bilaget skriver "navngiven godkendelse før drift i produktion".

## Arbejdsgang

1. Find læseren, og hvad læseren skal beslutte eller gøre.
2. Skriv konklusionen først: hvad sker, hvem gør det, hvornår.
3. Skriv resten i korte hovedsætninger. Flyt opremsninger til punkter eller
   tabel.
4. Sæt tal, dato, ejer og status på alt, der kan få det. Opfind ingen af dem.
   Mangler en oplysning, så skriv, at den mangler, eller spørg.
5. Stryg indledninger, gentagelser, forstærkere og kancelliord.
6. Sammenlign med kilden: tal, datoer, forbehold, negationer og "skal/bør"
   skal være uændrede.
7. Læs højt i tankerne. En sætning, der kræver to læsninger, deles.

## Output

Returnér den færdige danske tekst uden indledning og uden tilbud om mere.
Bevar dokumentets formatering. Hvis du stryger eller ikke kan udfylde noget
væsentligt, så sig det i én linje efter teksten.

Se [formuleringer](references/formuleringer.md) for faste vendinger, ordvalg
og før/efter-eksempler.
