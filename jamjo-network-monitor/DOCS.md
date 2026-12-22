# Organizer

Från version 2.0.3 heter Dagskoll **Organizer**. Uppdatera den befintliga appen i Home Assistant. Appens ID `jamjo_network_monitor` och sensorernas ID:n är oförändrade.

## Arkivbevakning och kommande TV-sport

Upptäck kontrollerar arkivsökningarna varje vecka. För varje fråga jämförs
antalet unika poster med Riksarkivets totalantal före ortsfiltret. Vid
överlapp mellan sidor kompletteras sökningen i en annan sorteringsordning.
Varje plats får högst 40 sidor per körning, med högst 1 000 poster per sida.
Gränsen ger begränsad täckning. Källfel och uteblivna sidor redovisas som
fel och kan prövas igen innan nästa vecka. Vid uppgraderingen utökas
bevakningen när en fullständig sökning lyckas. Tidigare fynd finns kvar.

I historikavsnitten under `sensor.dagskoll_explore` visar `scanned` summan
av de unika träffarna per sökning. En arkivpost kan finnas i flera sökningar.
`pages` räknar hämtningar och `failed_queries` anger antalet felande sökningar.

Sport på TV kommande hämtar fyra ligatablåer var tredje timme. I
`sensor.jamjo_sport_pa_tv_kommande` anger `empty_pages` vilka ligasidor
som uttryckligen har en tom tablå. `failed_pages` anger vilka som inte gick
att läsa helt. Om läsfel lämnar veckan utan användbara sändningar behålls
den föregående tablån och uppdraget visar fel.

## Publicerade appversioner

I `sensor.delin_hub_uppdrag` anger attributet `versions` vad som har publicerats
för telefonen, klockan och urtavlan. Telefonens rapport om installerade och
observerade paket hålls separat. Vilken urtavla som visas på handleden kan
inte avgöras av en installerad paketversion.

Jobbet **Publicerade appversioner** hämtar `android/latest.json` efter start
och sedan varje timme. Alla tre paketen måste höra till samma publicering.
Vid fel behålls föregående värden och tidpunkten för senaste lyckade hämtning
i `Releasekontroll`. Jobbet ingår från version 1.0.208.

För en separat kontroll med befintliga HA-uppgifter i miljön, kör
`python scripts/installation_manifest.py --sync-releases` från projektroten.
Det jämför med uppdateringskanalen och skickar endast de tre publicerade
versionsfälten om de behöver ändras. Kommandot läser tillbaka resultatet
och lämnar `Installationskontroll` och enheternas rapporter orörda.
Det fungerar även med 1.0.207. Bilstereon har en separat uppdateringskanal
i `android/bilvaljaren.json` och följer ett eget versionsnummer.

## Målservice från 1.0.79

Allsvenskans egen matchkälla kompletterar SVT Text med kommande avsparkar
och uttryckliga slutbesked. HA kontrollerar var femte minut utan match och
var 20:e sekund från tio minuter före avspark och under match.
Telefonens Matcher kan avsluta en bevakning manuellt; detta är inte ett
bekräftat slutresultat. Den uppdaterade telefonappen har en kompakt matchrad
i nattvyn. Klockans uppdatering kan schemalägga direkt HA-reserv efter
kommande avspark utan tät hämtning hela dygnet.

Appen läser status från de fyra OpenWrt-puckarna via SSH och publicerar mätvärden till Home Assistant genom MQTT.

Från version 1.0 hämtar appen MQTT-adress och tillfälliga tjänsteuppgifter direkt från Supervisor. MQTT-fälten från äldre versioner finns bara kvar för uppgraderingskompatibilitet och används inte längre.

Efter start ska loggen visa Kök, Lillstugan, Sovrum och Vardagsrum som `online`. Appen startar automatiskt igen efter omstart av Raspberry Pi.

## Nyheter, Skvaller och Trender på nätet

Från 1.0.66 finns tre separata flöden. Nättrender bygger på Know Your Meme
och Google Trends och visar betydelse, ursprung, illustrativa exempel och
osäkerheter. Skvaller hämtas från Nöjesbladet, BBC Entertainment och från
1.0.72 även Flashbacks aktuella kändis- och kreatörstrådar. Skvallerbedömningen
söker öppna kompletterande källor, inklusive Flashback och Reddit, och
prioriterar en relevant öppen länk framför en betalvägg. Länkar måste finnas
i sökverktygets verkliga resultat. **Fördjupa** gör en ny webbsökning.
Vanliga nyheter bedöms från RSS-underlaget. Från 1.0.76 gör även
nättrendbedömningen kompletterande webbsökning.
En söktopp är inte automatiskt ett nätfenomen.

Aktuella forumrykten får tas med utan mediebekräftelse, med **Obekräftat**
i rubrik och sammanfattning. Många läsare eller inlägg visar intresse och
gör inte ett påstående mer bekräftat. Flashbacks aktuella ämneslista filtreras
till kändisskvaller och videokreatörer: minst 10 läsare vid hämtningen och
20 svar totalt. Historiska svar redovisas inte som nya svar. Upp till tolv
trådar hämtas, varav ett balanserat urval delar skvallrets åtta AI-platser
med tidningskällorna per körning. En trådrubrik ensam räcker inte för en
sammanfattning av dess påståenden; aktuellt innehåll söks först.
Aktiva trådar kan ombedömas efter sex timmar, även om de tidigare valts bort.
Övriga källor fortsätter om Flashback inte kan läsas. Sökningen har högst
180 sekunders ordinarie väntetid och kan öka AI-kostnaden för nya skvallerposter.

Från 1.0.75 ingår dessutom r/popculturechats offentliga Reddit Hot-RSS som
egen källa. Högst tolv poster läses; bara poster från de senaste sju dagarna
med en direkt Reddit-länk kan bli kandidater. Gamla fastnålade poster och
odaterade poster tas inte med. Publiceringstid prioriteras framför en
senare uppdateringstid. Forumaktivitet och källstatus hålls isär även här;
RSS ger inga tillförlitliga siffror för röster och kommentarer.
Reddit delar det balanserade skvallerurvalet med övriga källor och aktiva
poster kan bedömas om efter sex timmar. Ett Reddit-fel hindrar inte de
övriga källorna från att hämtas.

Från 1.0.76 är Reddit r/OutOfTheLoop och Flashbacks aktuella trådar med
uttrycks-, meme- eller trendanknytning också egna trendkällor. Flashbacks
lista läses bara en gång för både skvaller och trender. Trådens starttid
gissas inte från hämtningstiden. Reddit-poster måste vara högst sju dagar
gamla. Trendurvalet delar tolv AI-platser mellan källorna och söker vidare
på Reddit, Flashback och relevanta originalkällor. Vanliga nyheter och
allmänna forumfrågor filtreras bort. Ett identifierbart nätfenomen och
en konkret förklaring krävs; en forumrubrik är inte ensam tillräcklig.
Uttryckets namn behålls, och osäker spridning eller okänt ursprung förklaras
separat. Forumkandidater kan ombedömas efter sex timmar.

Följda skvallerämnen får från 1.0.78 en separat bedömning med upp till tre
platser utöver de åtta vanliga skvallerplatserna och visas före övriga poster.
Det kan innebära ett extra begränsat AI-anrop när sådana kandidater väntar.
Den vanliga poänggränsen får
inte dölja sådana träffar, men avvisat material med noll poäng visas aldrig.
Det höjer inte uppgifternas källstatus och aktiverar inga pushnotiser.
När **Drake** finns bland följda ämnen avses rapparen Aubrey Drake Graham,
även kallad Drizzy. Namnlika personer som Drake Bell eller Nick Drake
prioriteras inte. r/Drizzys offentliga nya-inläggsflöde kompletterar övriga
källor. Dessutom görs en riktad webbsökning var sjätte timme även om
forumflödena inte svarar. Bevakningsfrågan är inte en nyhet: modellen måste
hitta aktuellt källunderlag eller utelämna posten. **Sluta följa: Drake**
stänger av denna extra källa och bevakning. Manuell ombedömning kan starta
en ny sökning tidigare. Bevakningen täcker tillgängliga källor, inte hela nätet.
Från 1.0.77 krävs också ett uttryckligt stöd för att det finns en konkret
händelse eller ett konkret rykte. ”Inget nytt hittat” visas inte som skvaller.
Att följa en artist eller välja ombedömning tömmer från 1.0.78 inte hela
urvalet medan första batchen behandlas. Tidigare poster ersätts när just
deras kandidater har bedömts på nytt. Utelämnade/avvisade poster tas då bort;
obehandlade poster och misslyckade batcher behålls inom sjudagarsgränsen.
Ändrade intressen eller uteslutningar rensar fortfarande gammalt underlag.

`news_include_gossip` styr det nya skvallerflödet. I HA finns
`switch.nyheter_skvaller`; `switch.nyheter_viralt` styr fortsatt nättrender.
Skvaller och trender delar `news_viral_relevance_threshold` (normalt 30).
Den äldre exakta standarduteslutningen `kändisskvaller` migreras en gång i
sparade inställningar. Egna sammansatta uteslutningar bevaras.

Alla kategorier får plats i historiken. Bara nyheter kan ge automatiska
pushnotiser; trender och skvaller visas i flödena. Modellen styrs av
`openai_news_model`, normalt GPT-5.4 mini.

## Börsmarknader

När `markets_enabled` är aktiverat hämtar appen svenska och stora
internationella börsindex var tionde minut. `markets_poll_minutes` kan ställas
mellan 5 och 60 minuter. Varje index publiceras med kurs, dagsändring i procent,
punktändring och källans kurstid. OMX Stockholm Benchmark GI och Cap GI används
som marknadsreferenser för den förvalda fonden; fondens officiella
jämförelseindex är en anpassad variant och indexvärdena är därför inte fondens
NAV eller en exakt värdering av fonden. Varje värde märks som pågående,
fördröjd kurs eller senaste stängningskurs. Yahoo Finance är inte en garanterad
realtidskälla.

## Väder

När `weather_enabled` är aktiverat hämtar appen en tredygnsprognos från
Open-Meteo för Stugan och Nygatan. Tobias telefon kan publicera en position till
`jamjo/weather/phone_location/set`; koordinaterna avrundas till två decimaler
innan de lämnar telefonen och sparas som ett retained MQTT-meddelande. Därmed
fortsätter HA att uppdatera telefonens senaste plats även när telefonappen är
stängd. `weather_poll_minutes` kan ställas mellan 5 och 60 minuter.

Prognoserna publiceras som `sensor.vader_stugan`, `sensor.vader_nygatan` och
`sensor.vader_tobias_telefon`. Senaste giltiga prognos behålls och märks som
gammal vid ett tillfälligt källfel.

## Längd och skidskytte

Jobbet Längd och skidskytte läser loppen i världscupen, VM och OS från två
officiella kalendrar. Längdskidorna kommer från FIS iCalendar-flöden per säsong.
Världscupen omfattar där även Tour de Ski. Skidskyttet kommer från IBU:s
kalendersida på biathlonworld.com. IBU:s resultat-API kräver inloggning och
används inte. FIS läses högst var trettionde minut. IBU läses vid varje körning.
Jobbet körs var trettionde minut, och var femte minut när ett skidskyttelopp
närmar sig eller pågår.

Resultatet publiceras som `sensor.jamjo_vintersport`. Tillståndet är nästa lopp
i klartext. Attributen innehåller:

- `races`: loppen från tolv timmar bakåt till fjorton dagar framåt, med start i
  UTC och svensk kalenderdag. Ett skidskyttelopp får status `live` först när IBU
  har startat det. IBU märker nästa lopp som live redan en timme före start, och
  ett lopp räknas aldrig som pågående före sin starttid.
- `events`: säsongens återstående tävlingsorter.
- `sources`: status per källa.

Telefonens kort och dashboardvyn Vintersport visar alla tider i svensk tid. Vid
ett källfel behålls det senast lästa schemat i `/data/winter_sports_state.json`
i upp till tre dagar och märks som gammalt.

## Sport på TV

Jobbet Sport på TV läser en gång i timmen vilka matcher och lopp som sänds i
svensk tv och strömningstjänster, från startsidan på tvmatchen.nu. Sidans
programdata ligger i själva sidan, så inget API anropas. Det körs bara när
Längd och skidskytte är påslaget.

Resultatet publiceras som `sensor.jamjo_sport_pa_tv`. Tillståndet är antalet
sändningar. Attributet `broadcasts` innehåller sändningarna från tolv timmar
bakåt till ett och ett halvt dygn framåt, med start i UTC, lagen eller loppets
namn, serien och kanalerna i ordning. Tv-kanalen kommer före strömningstjänsten.
Spelbolag och tv-distributörer som sidan listar bland kanalerna tas bort.

Startsidan täcker bara dagens sport. Därför läser jobbet Sport på TV kommande
var tredje timme liga-sidorna för serierna som Sport-sidan följer:
Hockeyallsvenskan, Allsvenskan, skidskyttets världscup och längdåkningens
världscup. Det ger de kommande åtta dygnen som `sensor.jamjo_sport_pa_tv_kommande`,
i samma form. Går en liga-sida inte att läsa blir statusen `delvis` och sidan
står i `failed_pages`. Går ingen att läsa ligger det senaste schemat kvar.
Båda sensorerna hålls under Home Assistants gräns på 16 kB; de sändningar som
ligger längst fram får ge plats först.

Telefonen slår ihop de två sensorerna. Kortet Sport idag på Idag och raderna på
Sport-sidan visar en kanal bara när sändningen börjar nästan samtidigt och
gäller samma två lag, eller samma gren, klass och disciplin. En sändning utan
klass i titeln, som "Teamsprint, Fristil - Kval", gäller båda klasserna. En
pågående match får kanalen från en sändning med samma lag som började de senaste
fyra timmarna. En match som källan bara ger dag och klockslag för, som SVT Texts
landskamper, bekräftas av en sändning med samma lag samma dag och klockslag: den
får då sin starttid och flyttar från "Tid ej bekräftad" till sin dag. Passar
flera sändningar med olika kanaler visas ingen kanal. Vid ett källfel ligger det
senast lästa schemat kvar i Home Assistant, och telefonen behåller sin senaste
kopia när Home Assistant inte svarar.

## Journalhistorik

Journalexporten från 1177 behandlas lokalt med `scripts/import_1177_journal.py`.
Importören skickar endast strukturerade värden för HbA1c, LDL, eGFR och
albumin/kreatinin. PDF-filen, journalanteckningar, beställare och vårdenheter
skickas inte vidare.

Den validerade sammanställningen sparas i appens beständiga lagring och
publiceras som `sensor.delin_hub_journalhistorik`. Sensorn är undantagen från
Home Assistants recorder-historik eftersom den redan innehåller sin egen
tidsserie. En ny journalexport importeras manuellt med:

```text
python scripts/import_1177_journal.py <sökväg-till-pdf>
```

## Privat DNA-rapport

Från 1.0.65 kan `jamjo/dna/command` med `{"action":"review"}` starta en
bakgrundsgranskning. Telefonens DNA-vy och den uppdaterade HA-dashboarden har
knappen **Granska igen**. Rapporten visar status, historik och forskningskällor.
Genotyper matchas lokalt; litteratursökning och AI-anrop gäller alltid samma
fasta offentliga markörurval och innehåller inga personliga genotyper.
Nya forskningsspår är obekräftade personliga tolkningar, inte beräknad risk.
En ny import behövs för markörer som inte fanns med i en äldre rapport.

Modeller väljs separat med `openai_network_model`, `openai_news_model` och
`openai_dna_model`. Tomt nätverksval använder det tidigare `openai_model`;
nyheter och DNA använder `gpt-5.4-mini` som standard. AI kräver befintlig
OpenAI-aktivering och API-nyckel. Utan AI fungerar omräkning och källsökning.

`scripts/import_dna_traits.py` läser en MyHeritage-råfil lokalt och använder
bara ett litet, fast urval markörer för vardagliga egenskaper. Den fullständiga
råfilen skickas inte till Home Assistant och ingår aldrig i Git eller appbilden.

Tolkningarna, använda markörer, säkerhetsnivåer och forskningskällor sparas i
appens privata lagring och publiceras som
`sensor.delin_hub_dna_egenskaper`. Resultaten är utbildande
sannolikhetsassociationer och ska inte användas som medicinska diagnoser.

```text
python scripts/import_dna_traits.py <sökväg-till-MyHeritage-csv>
```

## Närvaro

Tobias telefon identifieras med den MAC-adress som anges i `tobias_phone_mac`. Appen läser riktiga associerade wifi-klienter från alla fyra OpenWrt-puckar och publicerar närvaro, starkaste RSSI samt ansluten puck. Lillstugans gästnärvaro räknas från riktiga klienter på Puck 2 efter att infrastrukturens MAC-adresser har filtrerats bort.

## SSH-nycklar

SSH-nyckeln lagras endast som `/data/ssh/id_ed25519` i appens beständiga
lagring och följer därför med vid uppdateringar. Ingen privat SSH-nyckel finns i
Git eller i appbilden.

En helt ny installation skapar en unik nyckel och skriver den publika delen i
loggen. Den publika nyckeln måste då läggas i
`/etc/dropbear/authorized_keys` på puckarna. Befintliga installationer behåller
sin redan installerade `/data`-nyckel automatiskt.

## Internettest från varje wifi-enhet

Varje OpenWrt-enhet har en knapp **Testa internet nu** i Home Assistant. Testet körs på den valda enheten och visar nedladdning, uppladdning, svarstid och jitter. Endast ett test kan köras åt gången. Ett fullständigt test belastar 5G-anslutningen och kan tillfälligt påverka gäster och strömmande media.

Alla enheter använder samma svenska testserver i Växjö, med en andra svensk server som reserv, så att resultaten kan jämföras mellan byggnaderna.

## AI-analys och manuellt godkända åtgärder

OpenAI-analysen skickar endast summerade mätvärden utan puckarnas IP-adresser, MAC-adresser, SSH-nycklar eller lösenord. Standardmodellen är `gpt-5.4-nano`.

`ai_remediation_enabled` är avstängt som standard. När funktionen aktiveras kan AI:n bara föreslå `none` eller omstart av en namngiven puck. Förslaget visas i Home Assistant men utförs inte förrän användaren trycker på **Godkänn föreslagen åtgärd**.

Skydden är fasta och kan inte ändras av modellen:

- förslaget upphör efter 30 minuter;
- samma puck har sex timmars åtgärdsspärr;
- en offline-puck kan inte startas om via SSH;
- endast puckar i den lokala inventeringen kan väljas;
- ett fast, förprogrammerat omstartskommando används;
- **Avvisa föreslagen åtgärd** raderar väntande förslag utan att köra något.

En helt offline puck kräver fysisk omstart eller ett separat smartuttag. Funktionen är inte automatisk självläkning; den är ett human-in-the-loop-flöde.
# Personliga nyheter och trender

Under **Konfiguration** kan du ändra intresseprofil, ämnen som ska väljas bort,
om vanliga nyheter och virala trender ska ingå, separata trösklar för vanlig
nyhetsrelevans och viral visning samt den högre tröskeln för
avisering, högsta antal nyhetsaviseringar per dygn samt tyst tid. OpenAI måste
vara aktiverat och ha en API-nyckel. Offentliga rubriker och trendunderlag
skickas för bedömning; lösenord, HA-data och hälsovärden ingår inte.


## Uppdrag och historik från 1.0.67

Källorna körs som separata jobb. Varje jobb kan bara ha en aktiv körning;
en ny begäran under arbetet köas till nästa körning. Fel bevarar senaste
lyckade tid och försöks igen inom högst en minut. `sensor.delin_hub_uppdrag`
publicerar jobb, senaste 50 kommandon, 100 händelser, 90 hälsodagar och
AI-användning. Historiken ligger i `/data/hub.json`. Core-paketet undantar
den stora statusentiteten från Recorder.

Telefonens Systemkontroll och HA-dashboarden Delin Hub visar status.
Kör igen begär ett nytt källjobb. DNA startas i Hälsa → DNA. Nyheter har
separata val för att hämta nytt och bedöma om. Gränser filtrerar upp till
300 sparade bedömningar från sju dagar utan ett nytt AI-anrop. Ordlistan
behåller upp till 100 poster. Följda termer prioriteras i det befintliga
källurvalet; detta är inte en fullständig bevakning av alla sociala medier.

Glookos `glooko_glucose_unit` ska motsvara kontots glukosenhet (mmol/L i
denna installation). Avslutade dygn hämtas för senaste veckan och sparas
centralt. Veckobilden kräver minst fyra matchade dagar, glukostäckning på
minst 70 procent och steg rapporterade efter kl. 21. Skillnader beskrivs
som observationer, aldrig som orsak eller behandlingsråd. Steghistoriken
kräver fortfarande synk från telefonen. Pumpens senaste synk visas separat
från tidpunkten då rapporten hämtades.

Installationsmanifestet genereras med `scripts/installation_manifest.py
--write`. `--check --record` jämför installerade Core-filer, dashboards och
tillägg samt läser Android-releasen. Telefon och klocka rapporterar sina
observerade versioner separat. Fysisk kontroll och en fullständig
provåterställning ingår inte i denna automatiska kontroll.


## Gemini

V?lj `ai_provider: gemini` och ange `gemini_api_key`. Beh?ll `openai_enabled`
aktiverat f?r AI-funktionerna; det ?r den befintliga huvudstr?mbrytaren.
I Gemini-l?ge skickas inga anrop till OpenAI eller Codex. Modellen ?r
`gemini-3.8-flash`. Ingen extra app eller lokal modell beh?vs.

F?r gratis anv?ndning kr?vs ett Google AI Studio-projekt med Free tier utan
fakturering och aktiverat Gemini API. Appen kan inte kontrollera projektets
fakturering. Ingen betalnivå aktiveras av appen. Uppnådd dygnskvot pausar
anropen till nästa midnatt i Stillahavstid, med en minuts marginal.
Övriga kvotfel pausar anropen en timme. Ingen annan tjänst används automatiskt.
Citatet visar orsaken och tid för nästa försök; föregående citat behålls.

Analys och sammanfattning anv?nder befintligt underlag. Webbs?kning,
webbaserade f?rdjupningar och nyhetsbed?mningar som kr?ver webbs?kning
?r ?nnu inte tillg?ngliga i Gemini-l?get och ger ett tydligt fel.
Sparade uppgifter beh?lls enligt respektive funktions befintliga felhantering.


### Tokenf?rbrukning

Strukturerade AI-indata skickas som kompakt JSON med alla v?rden bevarade.
Nyhetsomg?ngar delar en tabell med k?llbakgrund i st?llet f?r att upprepa samma
text f?r varje artikel. Forskningsgranskningen h?mtar fortfarande f?rska k?llor,
men kan ?teranv?nda en tidigare komplett AI-f?rklaring i h?gst sju dagar n?r
hela AI-underlaget, katalogversionen, instruktionerna och modellen ?r identiska.
?ndringar eller felaktig cache ger ett nytt anrop; API-fel sparas inte som svar.
F?rklaringens ursprungliga datum bevaras ?ven n?r den ?teranv?nds.

Modell, kvalitetsskydd och svarsl?ngdsgr?nser ?r of?r?ndrade. Verklig
tokenbesparing beror p? k?llf?rdelning och hur ofta underlaget ?ndras.
