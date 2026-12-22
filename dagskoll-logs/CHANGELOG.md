## 0.4.4

- Tillägget, sidopanelen och loggvyn heter nu **SigNoz Loggbrygga**. Adresser, kö, historik och behörigheter är oförändrade.

## 0.4.3

- Loggbryggan kvitterar lagrade rader efter att skrivningen har lyckats. En ogiltig rad stoppar inte resten av leveransen.
- Läsningar visar luckor och fortsättningsmarkör. Efter avbrott behålls väntetiden tills journalen eller SSH-strömmen återhämtat sig.
- HA-reläet kräver administratör för inskickade loggar. Kontrollera klientkonton och SigNoz-konfiguration före installation.

## 0.4.2

- Tillfälliga läsfel för sparade positioner och överlapp försöks om i samma lästråd. Bryggan hämtar inga nya rader innan den sparade positionen har kontrollerats.
- En position per källa sparas i det befintliga kvittensregistret. Även vid avbrott under första läsningen kan bryggan återanvända samma händelse-id när startfönstret förskjuts och JSON-filer saknas.
- Nyckelmarkörer känns igen även på överlånga rader och över läsgränser i journal och SSH. Journalens maskering överlever avbruten läsning och förlorad startmarkör. En omspelad storleksvarning får samma id.
- Vid uppgradering kan även en position från 0.4.1 med en överlång rad läsas vidare utan att börja om från slutet av journalen.

## 0.4.1

- Hämtar journalen i korta anrop med sparad läsposition. Högst två journalanrop får vara aktiva samtidigt. Bryggan håller inga väntande journalströmmar öppna.
- Vid hög belastning läses flera sidor i följd. Manuella stopp, omstarter och fel vid lagring ska inte flytta markören förbi en okvitterad rad.
- Kända läsanrop från bryggan i Supervisors egen informationslogg räknas separat. Nya EMFILE-fel vid väntan på journalen får felnivå. Tidigare loggar lämnas orörda.

## 0.4.0

- En avbruten Supervisor-ström väntar 15, 30, 60 sekunder och därefter som längst 15 minuter mellan försöken. HTTP-rubriker, gammal historik och eftersläpande livstecken räknas inte som återhämtning.
- Granskningen begränsar varje källas sökning till löpnumren i tidsfönstret. Status läser ett eget skrivskyddat ögonblick av registret.
- SigNoz loggbrygga behåller tidigare adress, behörigheter, insamlare och granskningsvyer. Direktläget tar bort det lokala dokumentet först efter verifierad återläsning. Befintlig historik ligger kvar under ordinarie gallring.

## 0.3.9

- När Supervisor bekräftar att ett tillägg med manuell start är stoppat pausas logginsamlingen för det. Det visas som **Stoppat tillägg** och insamlingen återupptas automatiskt vid nästa kontroll efter start.
- Fel vid kontrollen och läsfel från aktiva loggströmmar syns fortfarande. Historik och sparade läspositioner behålls.

## 0.3.8

- När en loggström från Home Assistant öppnas igen jämförs de senaste 400 raderna i ordning. Om den sista raden också förekommer tidigare i historiken kunde gamla fel annars registreras på nytt ungefär var 66:e sekund.
- Nya identiska rader efter det matchade avsnittet sparas var för sig. Vid avbrott sparas även rader som inte säkert kunnat matchas. Tidigare historik, sparade läspositioner och SSH-insamlingen behålls.

## 0.3.7

- Loggen räckte bara 4,5 dagar: cirka 480 000 poster kom in per dygn och radgränsen på 2 miljoner gallrade de äldsta oavsett källa, så telefonens och bilens loggar trycktes ut av Home Assistants rutinuppdateringar.
- Rutinmässiga uppdateringar från Home Assistant (sensorvärden och ändrade attribut, cirka 150 000 per dygn) sparas inte längre som egna poster. De räknas per domän i `ha.state_updates` en gång i timmen. Otillgänglighet, nya och borttagna enheter, ändrade lägen för annat än sensorer, automationer och tjänsteanrop sparas som förut.
- En tyst loggström som öppnas igen efter vilan uppdaterar bara källans status (cirka 60 000 poster per dygn färre). Övergångar till och från fel sparas som förut.
- Gallringen har två nivåer: vanliga poster tas bort först. Varningar, fel och allt från `keep_sources` (normalt telefon, klocka och bil) tas bara bort när inga vanliga poster finns kvar eller efter `retention_days`. Status visar `retained_kept_from` och `retained_routine_from`.
- Redan sparade poster märks om i omgångar om 50 000 per minut efter uppdateringen. Inga poster tas bort av uppdateringen själv.

## 0.3.6

- Ökar väntetiden vid upprepade insamlingsfel från 15 sekunder till högst 15 minuter. Varje försök behåller sin felpost, antal misslyckade försök och nästa väntetid; återhämtning återställer väntetiden för just den källan.
- Visar äldsta och senaste mottagna händelse samt radgränsen i status och loggvyn. Lagringstid är ett tak, inte ett löfte om full historik.
- Befintliga loggposter, kvittenser och räknare bevaras. Installationen ska verifieras separat.

## 0.3.5

- Läser uttryckliga loggnivåer efter ett verifierat journalprefix med tidsstämpel, värdnamn och program/PID. Dockers egna varningar blir inte ERROR enbart för att meddelandet innehåller "error" eller "failed".
- Ursprungliga meddelanden, tidsfält och redan lagrade loggposter/nivåer bevaras.

## 0.3.4

- Klassificerar Cloudflareds uttryckliga avbrutna klientbegäranden separat från tunnelhaveri, med ursprunglig felgrad och råpost bevarade.
- Använder Supervisors aktuella app_config-metadata med samma monteringsplats och läs-/skrivrättigheter.

## 0.3.3

- Loggposter följer tjänstens uttryckliga JSON-, syslog- eller textnivå före ord som "error" i själva meddelandet. Normala SSH-avslut, Thread-notiser, Matter-information och Cloudflare-varningar får rätt nivå.
- Ursprunglig transportnivå och klassningsgrund bevaras som metadata. Verkliga kritiska meddelanden behåller kritisk nivå. Äldre lagrade poster ändras inte.

## 0.3.2

- Fullständig felgranskning kan åter ge en kontrollerad återanslutningsknapp
  när den aktuella felposten är verifierad på samma sida och loggkällans
  serverstyrda återförsök får väckas. Friska eller tysta källor påverkas inte.
- Verkliga misslyckade insamlingsanslutningar klassas som ERROR så deras
  verifierade ankare ingår i felgranskningen. Tysta lästimeouter, vänteläge
  och planerade stopp får fortsatt normala nivåer.

## 0.3.1

- Säkerhetskopiering pausar endast loggappen under kopieringen och återstartar
  den därefter. Det ger en stabil SQLite-kopia och undviker att tillfälliga
  markörfiler försvinner medan arkivet skrivs.

## 0.3.0

- Nytt läsläge `error_groups` räknar samtliga kvarvarande råa ERROR/CRITICAL i
  ett låst mottagningsfönster och övre sekvensnummer, utan 400-radersgräns.
- Exakta grupper har stabila ID:n och först/sist-evidens. Hela normaliserade
  feltexten används; felkoder och diagnostiska suffix behålls. Äldre socat-
  stderr-notiser ingår med ursprunglig nivå och förklarande klassning.
- HMAC-skyddade markörer ger högst tio grupper per sida och gäller i 24 timmar.
  Förlust av nödvändiga felposter, ändrat underlag, utgång, tids- och
  storleksgränser ger uttryckliga fel. Orelaterad INFO-gallring tillåts när
  felinventeringens digest är oförändrad; startens globala antal bevaras.
- Markörnyckeln skapas enbart vid tjänstestart i privat `/data`; GET skriver
  ingen inventering till databasen. Begränsad RAM-cache kan återbyggas efter
  omstart. Aktuell källhälsa redovisas separat från den fasta inventeringen.

## 0.2.0

- Läsande dygnsöversikt räknar hela det kvarvarande mottagningsfönstret och
  ger ett begränsat, balanserat evidensurval för HA:s AI-granskning via MCP.
- Redovisar aktuell källhälsa, kö-/gallringsgränser och äldre klassningsartefakter
  separat. Tysta Supervisor-strömmar återöppnas utan falskt enhetslarm.
- Separat adminnyckel kan väcka en verifierat felande insamlares återförsök.
  Åtgärden har beständigt dubblettskydd och audit; inga enhetskommandon körs.
- Höjer standardgränserna till 2048 MiB och 2 miljoner poster. Befintliga
  installationers options måste ändras uttryckligen; faktisk täckning redovisas.

## 0.1.4

- Visar HTTP-batchkällor som Senast mottaget, med bevarad mottagningstid.
  En omstart gör inte tysta telefon-/klockkällor till felande anslutningar.
- Endast verkliga strömkällor markeras som återanslutande vid start.

## 0.1.3

- Hämtar Observer-loggen via HAOS värdjournal och dess stödda identifierare.
- Återställer upptäckarens status när tilläggsupptäckten åter fungerar.

## 0.1.2

- Startar Python med s6-miljön återställd så HA-/Supervisor-autentiseringen
  finns tillgänglig för de verkliga insamlarna.
- CI verifierar autentisering från den körande insamlaren med en syntetisk
  Supervisor-tjänst, utan att skriva några nycklar i testresultaten.
- Klassar socats egna N/I/D/W/E/F-nivåer före OpenWrts generella stderr-etikett.
- Visar numerisk HTTP-felkod för felande insamlare och en autentiserad
  statusflagga för närvaro av Supervisor-inloggning.

## 0.1.1

- Maskerar även sammansatta nyckelnamn som `mqtt_password`, `zte_admin_password`
  och `codex_access_token` i text från konfigurations- och valideringsfel.
- Hanterar citerade värden och escapade citattecken i Pythonrepr och JSON.

## 0.1.0

- Gemensam lokal SQLite-logg med hållbara kvittenser och dubblettskydd.
- Autentiserad mottagning med separata nycklar per källa.
- Sökbar vy i Home Assistant med källstatus och lagringsöversikt.
- Automatisk gallring och begränsad lagring, köer och anropsstorlek.
- Insamling av filtrerade HA-/systemloggar och händelser samt nätverksloggar via SSH.
- Läsande AI-/MCP-verktyg via Home Assistant med tidsavgränsning och citerbara händelse-ID:n.
