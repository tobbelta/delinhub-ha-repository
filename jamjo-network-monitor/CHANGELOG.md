## 2.0.37

- Se värde, trendpil och ålder i den löpande aviseringen. När livevisningen är på ger **Visa stort** en separat blodsockervy som kan öppnas på låsskärmen.
- Lägg till **Blodsocker** i snabbpanelen och som widget från **Inställningar → Now Bar**. Aviseringen, widgeten och snabbknappen öppnar Hälsa.
- Översikt, Hälsa och nattläget visar tydligare när uppgiften är gammal eller mättiden är okänd.
- Den gemensamma Android-koden är 10253. Inga nya datakällor eller ändrade larmgränser.

## 2.0.36

- Välj **Starta test** överst i **Bil → Nu** på den parkopplade Android-telefonen och sedan **Starta test** på stereon. Kortet visar tid, vad telefonen gör och vilka träffar stereon har fått i vart och ett av tre steg.
- Du kan avbryta, läsa resultatet i kortet och testa igen. Äldre stereor utan delrapporter visar resultatet i bilen. En pågående manuell sändning lämnas i fred.
- Den gemensamma Android-koden är 10252.

## 2.0.35

- Välj **Tillåt automatiskt bilprov** i **Bil → Nu** för ett engångsprov tillsammans med stereon via Bilväljaren i HA. Du kan avbryta från telefonen. En manuell sändning lämnas i fred.
- Organizer visar i den privata diagnostiken när du ber om att starta Organizer-signalen och när Android bekräftar sändningsstart och förnyelse. Stereons mottagning kontrolleras separat.
- Det går att följa behörighet, saknad parkoppling, otillgänglig Bluetooth-sändning, fel, appens synlighet och varför sändningen slutade. Händelserna har fasta namn och innehåller inga signalvärden eller personuppgifter.
- Den gemensamma Android-koden är 10251.

## 2.0.34

- Qashqai Auto har en provguide för parkerad bil. Två tillfälliga räknare på stereon visar träffar för adressbaserad närsökning och Organizer-signalen var för sig.
- Om stereon tar emot en Organizer-signal som den inte kan verifiera går det att följa upp i diagnostiken. Kontrollera klockorna och kopplingen mellan telefon och stereo.
- Den gemensamma Android-koden är 10250. Ändringarna gäller stereon. Sökgränser och anslutningar är oförändrade.

## 2.0.33

- I Qashqai Auto kan en redan godkänd medpassagerares telefon kännas igen även när det gått mer än en minut sedan stereon läste listan över parkopplade telefoner. Det kräver en ny, igenkännbar Bluetooth-signal och samma aktiva session.
- Närsökningen använder signalens mättid. Fördröjda signaler från före avfärd ska inte lägga till en medpassagerare under resan.
- Den gemensamma Android-koden är 10249. Ändringarna gäller stereon.

## 2.0.32

- Organizer kan visa en privat notis för en återkommande telefon utan profil. Välj profil när bilen står stilla. Kända telefoner ger ingen notis.
- Ny tillfällig Bluetooth-signal för den lokalt kopplade telefonen. Starta den frivilligt i Bil och välj signalens profil i Qashqai Auto. Kräver stereo 2.0.32.
- I **Bil** kan du namnge en medpassagerares telefon eller knyta den till en befintlig profil utan att göra den valbar för anslutning. Skapa nya profiler i HA under Bilväljaren. Android-koden är 10248.

## 2.0.31

- Jämjökartan i Organizer och HA har samma rumsindelning, platsnamn och lampfärger som iPad. Förråd och Lillasovrummet har varsin plats i utbyggnaden.
- Tryck på ett område för att tända de släckta lamporna. När alla är tända släcker ett tryck hela gruppen.
- Kartan visar också värmepump, pågående disk, kontaktbortfall och när uttaget för Ved eller Strålkastare rapporterar noll watt trots att det är på.
- Android-koden är 10247.

## 2.0.30

- I Jämjö visar knappen Detaljer rum, altaner och gårdens platsnamn direkt på styrkartan i HA och i telefonen. Det går fortfarande att styra lamporna när namnen visas.
- På iPad visas enbart kartan med platsnamn, tre temperaturer och tryckbara ljuspunkter. Pilen på gräset går tillbaka till översikten.
- Android-koden är 10246.

## 2.0.29

- I Jämjö går det att växla mellan lampstyrning och en förstoringsbar planskiss med rum och altaner. HA och iPad visar samma skiss som telefonappen.
- Telefonen har större reglage ordnade efter plats. P-plats, Gavel, Hörnlampa, Sovrumsdörr och Förrådslampa följer namnen på gården. Befintliga lampor, givare och automationer behåller sina ID:n.
- Android-koden är 10245.

## 2.0.28

- Utekartan visar temperaturen i Lillstugan, TV-rummet och köket. Tryck på ett rum för att se luftfuktighet, batteri och när värdena rapporterades.
- Lillstugan visar också elementets status och aktuell effekt när den är känd. Rörelse vid strålkastarna visas separat från garaget.
- Android-koden är 10244.

## 2.0.27

- Groventré Lillstugan har fått en egen knapp och dimmer på utekartan i Organizer, i Home Assistant och på plattan. Garage-knappen har flyttats åt vänster. Garagets rörelsevakt och snabbvalen fungerar som tidigare.
- Android-koden är 10243.

## 2.0.26

- Utekartan visar Förråd, Ved och Strålkastare i Organizer, i Home Assistant och på plattan. De två strålkastarna till höger har ett gemensamt reglage.
- Förråd ingår i Kväll och gångljus. Ved och Strålkastare tänds var för sig och släcks också med Allt av. Altanens knappar styr nu bara de två altanlamporna.
- Android-koden är 10242.

## 2.0.25

- På kartan för utebelysning kan du styra garagelampan och se om rörelsevakten vid Lillstugan känner av någon. Funktionen finns i Organizer, i Home Assistant och på plattan.
- Android-koden är 10241.

## 2.0.24

- Under Hemma → Stugan i Organizer och i Home Assistant visas kökstermometerns temperatur, luftfuktighet och batterinivå i Jämjös huvudbyggnad. Varje mätvärde har egen rapporttid. Värmepumpens givare visas separat.
- Android-koden är 10240.

## 2.0.23

- Organizer och besökskortet i Home Assistant visar hur du delar profiler via Resor på stereons startsida. Qashqai Auto kan söka efter flera kända telefoner och visar sökstatus på startsidan.
- Android-koden är 10239.

## 2.0.22

- I Organizer på telefonen och i Home Assistant kan du se hur mycket el värmen i Lillstugan har förbrukat och hur länge den har varit på. Du kan justera priset per kWh för att uppskatta kostnaden.
- Android-koden är 10238.

## 2.0.21

- I Köksfynd på telefonen och i Home Assistant kan du se begagnade kök och skåp för upp till 10 000 kr.
- Android-koden är 10237.

## 2.0.20

- Du kan ändra önskad temperatur i Lillstugan både i Organizer på telefonen och i Home Assistant.
- Android-koden är 10236.

## 2.0.19

- I telefonen visar personsidan senaste besökstiden för varje plats. I tidslinjen får varje besök ett eget intervall. Första och sista Wi-Fi-observation visas när ankomst eller avslut är okänt.
- Qashqai Auto väntar på stabil Bluetooth innan ett telefonbyte får fortsätta. Resesällskap låter bytet gå före sina extra Bluetooth-kontroller.
- Organizer och HA-tillägget följer den gemensamma versionen. Android-koden är 10235.

## 2.0.18

- I Organizer kan du styra utebelysningen direkt på den nya bilden av Jämjö. Lillstugans Hörn och Altan vardagsrum har egna reglage. Altanslinga styr båda sidor av huset med samma uttag.
- Samma bild finns som separat kort för Home Assistant. Tryck för att tända eller släcka och håll inne för att öppna lampans inställningar.
- Separat i HA kan BILRESA med två knappar styra Kväll, Allt av, altanen och ett tillfälligt gångljus mellan husen.
- Android-koden är 10234.

## 2.0.17

- De egna panelerna i Home Assistant kan få samma sidhuvud, flikar och kort som Hantera Pi. Utseendet installeras separat från apparna.
- I Qashqai Auto kan du välja vad du vill hitta längs vägen med ett tryck på skärmen.
- Android-koden är 10233.

## 2.0.16

- På **Idag**, under **Personer** och i bilvyn visar en grön markering när en delad profil känns igen via telefonen. Manuell närvaro och en äldre telefonobservation visas separat.
- Automatisk närvaro kräver Qashqai Auto 2.0.16 och Organizer Wi-Fi 1.8.2. Uppdatera även besökskortet för att se den i HA. Befintliga profilkopplingar och delningsval behålls.
- Android-koden är 10232.

## 2.0.15

- Organizer jämför en automation med den senaste regeln i HA efter att behörigheten kontrollerats. Vid en upptäckt konflikt får du öppna regeln igen.
- Personer visar när en enhet har kopplats från Wi-Fi även om besöket ännu är öppet. Nygatan visar okänd närvaro vid ett tillfälligt läsfel.
- Urtavlan ingår i versionsöversikten. Klockan behåller väntande godkännanden när urtavlan inte går att läsa. HA behåller nyare tidsstämplade rapporter när äldre rapporter kommer senare.
- Android-koden är 10231.

## 2.0.14

- Tryck på ett porträtt under Hemma på Idag för att öppna personens uppgifter. I Organizer kan du jämföra Bilen, Nygatan, Huvudbyggnaden och Lillstugan och filtrera tidslinjen med besök och bekräftade resor.
- Qashqai Auto visar på startsidan vilka telefoner som känns igen och vilka personer som är bekräftade medresenärer.
- Android-koden är 10230. Befintliga personkopplingar används.

## 2.0.13

- Qashqai Auto kan nu visa i diagnostiken om stereon ser en telefon och vad som hindrar profilmatchning, även före en resa. De nya händelserna innehåller inga namn eller enhetsidentifierare.
- Organizer och Home Assistant följer den gemensamma versionen. Android-koden är 10229.

## 2.0.12

- Qashqai Auto börjar leta efter anslutna telefoner direkt när Resesällskap är aktivt, även när bilen står stilla. Vid rörelse kontrolleras telefonerna igen.
- Organizer och Home Assistant följer den gemensamma versionen. Android-koden är 10228.

## 2.0.11

- I Organizer kan du pausa väckningsljuset och andra scheman på Pi:n tills vidare eller till ett datum, hoppa över en körning och återaktivera. Välj Hemma → kalenderikonen → Scheman.
- Funktionen kräver uppdaterade schematjänster på Nygatan och motsvarande kommandon i Home Assistant. Utan dem fungerar den tidigare tidsredigeringen som vanligt. Android-koden är 10227.

## 2.0.10

- I Organizer på telefonen visar Hemma → kalenderikonen → Scheman tidsstyrda HA-automationer även när de saknas i den tidigare kalendern. Välj HA-tider för att samla dem.
- Tryck på ett schema för att pausa, aktivera, redigera eller ta bort hela automationen. Välj Nytt schema för att skapa en. Behörigheter och skydd för regler i HA gäller fortfarande. Android-koden är 10226.

## 2.0.9

- I Organizer på telefonen kan en HA-administratör öppna Hemma → Hemscheman → Automationer. Där går det att söka, pausa och aktivera regler samt skapa, ändra och ta bort redigerbara HA-automationer.
- Scheman för andra system finns kvar på fliken Scheman. Android-koden är 10225.

## 2.0.8

- I telefonen sitter knappen för att koppla en besökare nu direkt under profilnamnet. Den är kvar när du rullar listan i Personer och Bilen. Dialogen lämnar plats för Androids navigeringsfält.
- Övriga appar och HA-delar följer med i den gemensamma utgåvan. Android-koden är 10224.

## 2.0.7

- Nu kan du se en ansluten telefon i bilen även när bilen står stilla och ingen resa pågår. Det gäller profiler som du valt att dela från Qashqai Auto. En sådan träff varken startar en resa eller bekräftar att personen följer med.
- För visning utanför resor behövs Qashqai Auto 2.0.7, Organizer Wi-Fi 1.8.1 och det uppdaterade besökskortet eller telefonappen. Android-koden är 10223.

## 2.0.6

- Fliken Personer i Organizer och HA samlar porträtt, kopplade besöksenheter, observationer på tre platser och bekräftade resor. Välj besökare för varje porträtt. Kopplingen kan tas bort utan att besökshistoriken ändras.
- Kräver Organizer Wi-Fi 1.8.0, privat porträttkatalog, uppdaterat besökskort och panel. Bilresor kräver delning från stereon. Android-koden är 10222.

## 2.0.5

- I alfan för Resesällskap går det att koppla stereons profiler och bilder till befintliga besökare i Jämjö och på Nygatan. Telefonen och HA visar bekräftat sällskap och telefonträffar var för sig.
- Kräver uppdaterad Wi-Fi-integration, besökskort och Bilväljaren i HA. Delning väljs på stereon. Android-koden är 10221.

## 2.0.4

- Telefonen, klockan, urtavlan och HA-tillägget följer Qashqai Autos nya version med diagnostik för Resesällskap. Android-koden är 10220.

## 2.0.3

- Dagskoll byter namn till Organizer i Home Assistant, på telefonen, på klockan och på urtavlan. Android-koden är 10219.
- Den nya ikonen har en turkos ring, en vit bock och en gul punkt. Telefonen stöder också temafärgade ikoner.
- Uppdatera den befintliga appen som vanligt. Inställningar, sensor-ID:n och historik finns kvar.

## 2.0.2

- Telefonen, klockan, urtavlan och HA-tillägget följer Qashqai Autos nya version. Android-koden är 10218. Resesällskap är en lokal alfafunktion i bilstereon.

## 2.0.1

- Telefonen skiljer på att färdigställa ett väntande fondköp och att redigera en färdig transaktion. HA kontrollerar villkoret medan posten är låst.
- Fondkoll kan se att HA redan kvitterat ett köp även om det tagits bort i telefonen. Uppdatera först `jamjo_funds` till 1.0.8, sedan Fondkoll till 0.5.1 och telefonen till 2.0.1.
- Nygatans Wi-Fi kan läsas via Pi:n utan att HA behöver göra egna SmartThings-anrop. Se [guiden för mätningen](../../nygatan-node/wifi/README.md).

## 2.0.0

- Telefon, klocka, urtavla och HA-tillägg delar nu versionsnummer. Den första utgåvan i serien har Android-kod 10216. HA godtar övergången från 215 och avvisar äldre eller blandade utgåvor.
- Telefonen behåller belysning, köksklimat och bekräftad närvaro på Nygatan. Efter ett kontobyte kasseras sena Wi-Fi-svar.
- Klockan hanterar avbrutna hämtningar och avslutade larm. Telefonen uppdaterar parkeringsregler när nästa ändring träder i kraft.
- Kontrollera administratörsbehörigheten för skyddade HA-anrop och loggreläet vid uppgradering.

## 1.0.215

- **Hemma → Nygatan → Belysning** använder de lokala reglagen i Home Assistant för elva lampor och uttag. Hallen behåller sin tidigare koppling. Leos rum visas fortfarande utan styrning.
- **Allt på** och **Allt av** skickar kommandon i mindre grupper. Appen läser tillbaka lampans läge efter en ändring och visar om någon lampa saknar kontakt.
- Telefon, klocka och urtavla får version 1.1.10.215. Ändringen gäller telefonen. HA-tilläggets funktioner är oförändrade.

## 1.0.214

- **Hemma → Nygatan** visar samma närvaro som Home Assistant för de boende. En färsk bekräftelse från Pi:n visas som **Hemma**. Utan bekräftelse visas **Inte bekräftad**. Övriga besökare finns kvar i Wi-Fi-listan.
- Telefon, klocka och urtavla får version 1.1.10.214. Ändringen gäller telefonen. HA-tilläggets funktioner är oförändrade.

## 1.0.213

- **Hemma → Nygatan** visar temperaturen i köket, luftfuktigheten och mätarens batterinivå när aktuella värden finns i Home Assistant. Utomhusprognosen visas separat.
- Telefon, klocka och urtavla får version 1.1.10.213. Ändringen gäller telefonen. HA-tilläggets funktioner är oförändrade.

## 1.0.212

- **Fonder** låter dig spara belopp och datum innan du fått köpkursen. Tryck på pennan vid det väntande köpet och fyll i köpkursen så räknas andelarna ut. Du kan också ange fondbolagets exakta antal.
- Telefon, klocka och urtavla får version 1.1.10.212. Ändringen gäller telefonens fondvy. HA-tilläggets funktioner är oförändrade.

## 1.0.211

- **Hemscheman** öppnas direkt i Dagskoll via kalendern under Hemma eller via Inställningar. HA-administratörer med Hemscheman installerat kan söka, ändra tider och veckodagar och se vilka uppgifter som hämtas från respektive källa.
- Appen kontrollerar sparade tider mot Pi:n eller Home Assistant. Den varnar om schemat hunnit ändras. Inventerade tider markeras separat.
- Platsväljaren under Hemma, sammanfattningen på startsidan och inställningarna har fått tydligare utformning på små skärmar och med större text.
- Telefon, klocka och urtavla får version 1.1.10.211. Ingen funktion i HA-tillägget ändras.

## 1.0.210

- **Jag har parkerat** sparar en gemensam markering i Home Assistant. Den visas på telefonen och på stereon även efter en omstart. Avsluta parkeringen själv eller kör iväg för att ta bort markeringen. Kräver Bilväljaren 1.3.132 i HA och Qashqai Auto 0.3.132 för stöd på stereon.
- **Visa senaste platsen** hämtar zoninformation utan att starta om parkeringen eller förnya en biljett.

## 1.0.209

- **Upptäck** följer Riksarkivets resultatsidor och kontrollerar att alla unika poster har kommit med. Vid överlapp kompletteras sökningen med annan sortering. Äldre arkivposter som hittas vid uppgraderingen markeras inte som nya fynd.
- **Sport på TV kommande** skiljer bekräftat tomma ligatablåer från läsfel. Giltiga sändningar från andra ligor finns kvar även när en serie saknar sändningar.
- Telefonen, klockan och urtavlan följer med till version 1.1.10.209.

## 1.0.208

- Dagskoll hämtar publicerade versioner för telefonen, klockan och urtavlan vid start och varje timme. **Releasekontroll** visar när hämtningen senast lyckades.
- Om någon paketuppgift saknas eller är felaktig behålls den senaste kompletta utgåvan. Enheternas egna versionsuppgifter visas separat.
- Telefonen, klockan och urtavlan följer med till version 1.1.10.208.

## 1.0.207

- **Nära mig** på telefonen visar en karta med numrerade träffar. Tryck på en markör eller välj **Markera på kartan** i listan. **Visa alla** tar dig tillbaka till översikten.
- **Mataffärer** söker livsmedelsbutiker. **Butiker** har kvar sitt bredare urval. Den nya kategorin kräver Bilväljaren 1.3.129 och Platstips 1.4.0 i Home Assistant.
- Klockan, urtavlan och Dagskolls HA-tillägg följer versionsnumret.

## 1.0.206

- Under **Inställningar → Aviseringar** kan du välja notiser och vibrationer för telefonen och klockan var för sig. Oförändrade val behåller telefonens befintliga spegling.
- I **Historik** kan du söka bland de 500 senaste posterna och filtrera på enhet och vibrationer. Tysta uppdateringar av glukos- och matchkort summeras per timme.
- Öppna den uppdaterade klockappen och tillåt aviseringar för att ta emot notiser direkt på klockan. Urtavlan följer versionsnumret. Ingen ändring av Home Assistants funktioner krävs.

## 1.0.204

- Målservice bortser från gamla officiella curlingresultat när spelschemat bekräftar lag, klass, match och datum. Oklara uppgifter och pågående matcher kontrolleras fortfarande.
- När HockeyAllsvenskan inte svarar visar Målservice fortsatt att uppgifter saknas. Under väntan på nästa försök loggas oförändrade fel som information. Nya misslyckade anrop och försämrad täckning rapporteras fortfarande.
- Uppdateringen gäller enbart HA-tillägget.

## 1.0.203

- Med **Nära mig** kan telefonen hämta tips om utflykter, evenemang, matställen, butiker och mackar från Home Assistant. Välj ett mål för att se riktning och avstånd fågelvägen eller öppna det i kartappen.
- Sökningen använder telefonens position på begäran. Den ändrar inte bilens läge eller körjournal. Kräver Platstips 1.0.2 och Bilväljarens HA-integration 1.3.123.
- Klockan, urtavlan och Dagskolls HA-tillägg följer den gemensamma versionen utan funktionsändringar.

## 1.0.202

- Dagskoll visar när Home Assistant bedömer att bilens senaste position ligger i en parkeringszon. En zon i närheten visas som en möjlig parkering. Även städer med parkering längs kantsten ingår.
- **Jag har parkerat** kan hämta ett aktuellt besked från Home Assistant även när ett äldre kort från stereon finns kvar. Ett äldre svar får inte ersätta en nyare parkering.
- Telefon, klockapp och urtavla får samma versionsnummer. Dagskolls HA-tillägg är funktionellt oförändrat. Zonbedömningen görs i Bilväljarens HA-integration 1.3.122.

## 1.0.201

- I Bil kan du slå av och på P utan att förlora den laddade parkeringskartan. Redan hämtade städer visas direkt, även efter ett avbrott. Telefonen hämtar upp till fyra städer samtidigt och visar **På · laddar** medan den väntar på att kunna visa parkeringar.
- Vid avbruten hämtning loggas bara antalet hämtade och väntade städer samt tiden. Kartfel loggas utan stadsnycklar.
- Telefon, klockapp och urtavla får samma versionsnummer. Dagskolls HA-tillägg är funktionellt oförändrat.

## 1.0.200

- Fonder på Idag visar nu OMXSB Cap GIs kursförändring sedan föregående stängning (till exempel +0,42 %, grön eller röd) tillsammans med kursen och klockslaget.
- Pengar ligger nu i menyraden och Hälsa under Mer. Under Inställningar → Meny: Hälsa och Pengar kan du byta tillbaka.
- Telefon, klockapp och urtavla får samma versionsnummer. Dagskolls HA-tillägg är funktionellt oförändrat.

## 1.0.199

- Fonder på Idag visar nu senaste kursen för OMXSB Cap GI (OMX Stockholm Benchmark Cap GI) i stället för portföljens kursändring. Fondvärdet i kronor ligger kvar. Kursen kommer från den marknadsdata tillägget redan hämtar.
- Hälsa och Pengar kan byta plats i menyn: Inställningar → Meny: Hälsa och Pengar. Den som flyttas hamnar under Mer, och ordningen sparas.
- Trendkurvan i Hälsa är ersatt av en blodsockerkurva med tidsaxel som du kan visa över 6, 12 eller 24 timmar. Valet sparas. Hälsotrender (GMI, insulin, steg) är oförändrade.
- Telefon, klockapp och urtavla får samma versionsnummer. Dagskolls HA-tillägg är funktionellt oförändrat.

## 1.0.198

- Parkeringskartan i Bil loggar nu hur kartorna hämtas och ritas (antal städer, ytor och linjer, aldrig positioner), så att en karta som inte syns går att felsöka. Ett oväntat fel vid hämtningen raderar inte längre det som redan är ritat.
- Telefon, klockapp och urtavla får samma versionsnummer. Dagskolls HA-tillägg är funktionellt oförändrat.

## 1.0.197

- Parkeringskartan i Bil visar nu även kantstenslinjer, där en stad anger parkering längs gatan som linjer i stället för ytor. Stockholm Södermalm syns som färgade streck i regelns färg. Grå streckade linjer är skyddade: läs skylten. Det går ännu inte att trycka på en linje för att se villkoren. Kräver Bilväljarens integration 1.3.120 i Home Assistant.
- Telefon, klockapp och urtavla får samma versionsnummer. Dagskolls HA-tillägg är funktionellt oförändrat.

## 1.0.196

- I Bil kan du visa eller dölja parkeringsytor på kartan. Tryck på en yta för att se villkoren. Telefonen kommer ihåg ditt val. Kartan kräver Bilväljarens integration 1.3.107 i Home Assistant.
- Med **Jag har parkerat** kan du se den senaste kända zonen även om bilen stått still i flera dygn. En äldre position visas med ursprungligt datum och klockslag och ger ingen ny parkeringsnotis. Kontrollera alltid skyltningen och biljetten innan du förlänger.
- Telefon, klockapp och urtavla får samma versionsnummer. Dagskolls HA-tillägg är funktionellt oförändrat.

## 1.0.195

- Telefonen hämtar nu listan över parkeringsstäder från Bilväljarens integration i Home Assistant. Jönköping och Huskvarna ingår från HA 1.3.106. Framtida städer med samma format kan läggas till i HA utan ny appversion. Telefonen sparar den senaste giltiga listan om nätet försvinner.
- Telefon, klockapp och urtavla får samma versionsnummer. Dagskolls HA-tillägg är funktionellt oförändrat.

## 1.0.194

- I Dagskoll på telefonen kan du trycka på **Jag har parkerat** även när bilen har stått parkerad längre än en halvtimme. Med Bilväljarens HA-integration 1.3.104 kan du se när bilen senast rapporterade sin position och vilken zon den kan ha stått i. Förläng parkeringen i betalappen. En ny manuell kontroll av en äldre position ger ingen ny notis.
- Telefon, klockapp och urtavla får samma versionsnummer. Dagskolls HA-tillägg är funktionellt oförändrat.

## 1.0.193

- Widget och urtavla tonar ned gamla uppgifter efter 12 minuter och tar bort värdet vid 20 minuter. Klockan jämför fördröjda uppgifter med sparad mättid även efter omstart. Pumpens synktid åldras löpande.
- Telefonen följer upp parkeringsvillkoren efter frånkoppling och kan rätta notisen när nätet återkommer. Fondöversikten visar kursdagen.
- Tillägget kan gå vidare om en leveransbekräftelse uteblir. Reservkontrollen visar när webbvägen svarar med ett fel. På Nygatan kan TV:n stoppas lokalt även om kanallistan inte går att hämta.

## 1.0.192

- Dagskoll på telefonen visar en utfällbar notis med parkeringsuppgifterna. Om stereon slocknar direkt kan telefonen visa en möjlig parkering från Home Assistant. Vid osäkerhet hänvisar notisen till skylten. Notiskanalen heter Parkeringsinfo.

## 1.0.191

- Dagskoll kan visa en möjlig parkeringszon från Home Assistant när stereon redan har stängts av. Knappen ”Jag har parkerat” finns på översikten. Vid osäker position behöver du kontrollera skylten. Kräver Bilväljarens integration 1.3.102 för den nya hämtningen.

## 1.0.190

- När stereon bekräftar en parkering i Växjö kan telefonen också hämta villkoren från Home Assistant. Telefonen frågar alltid i den stad stereon har bekräftat, och en ändrad karta eller spärr i en stad påverkar inte den andra.

## 1.0.189

- När stereon bekräftar en parkering i Kalmar kan telefonen hämta villkoren från Home Assistant. Om kartunderlaget har ändrats eller villkoren har gått ut hänvisar appen till skyltningen på plats.
- Telefonen, klockappen och urtavlan visar nu samma versionsnummer under Appversioner.

## 1.0.188

- Telefonens översikt visar parkeringskortet från Qashqai Auto vid en bekräftad parkering i Kalmar. Första gången bekräftar du din profil medan Android Auto är anslutet. Parkeringsinfo behöver vara aktiverat på stereon.
- Fonder visar OMX Stockholm Benchmark Cap GI från Home Assistant med indexnivå, förändring från föregående stängning och noteringens tid.

## 1.0.187

- Kanal på Sport-sidan (Tobias 10 december: "på sport sidan i telefon appen så står inte vilken tv kanal som visar det"): matcher och lopp på Sport-sidan visar kanalen på en egen rad med en tv-ikon, till exempel "TV4 Hockey" eller "SVT2". Det gäller även en pågående match. TalkBack läser "Sänds i TV4 Hockey".
- Hela veckan: ett nytt jobb i tillägget, Sport på TV kommande, läser var tredje timme tvmatchen.nu:s sidor för Hockeyallsvenskan, Allsvenskan och världscuperna i skidskytte och längd. Det publicerar de kommande åtta dygnen som `sensor.jamjo_sport_pa_tv_kommande`. Tidigare visste telefonen bara dagens kanaler.
- Bekräftad tid: en match som SVT Text bara ger dag och klockslag för, som en landskamp, får sin starttid när tv-tablån har samma lag samma dag och klockslag. Den flyttar då från "Tid ej bekräftad" till sin dag och syns på Sport idag med kanalen.
- Lopp utan klass i tv-titeln, som "Teamsprint, Fristil - Kval", får kanalen för både damer och herrar. Ordet "Hockey" i ett lagnamn räknas inte längre som en del av namnet, så "Modo Hockey" och "MoDo" är samma lag.
- Klockan är oförändrad.

## 1.0.186

- Hälsa (Tobias 10 december: "widgeten på översikten som visar blodsocker även ska visa antal steg (widgeten kan döpas om)"): blodsockerkortet på Idag heter Hälsa och visar dagens steg till höger om värdet. Raden under värdet säger tid och ålder; "mmol/L" fick ge plats åt stegen. Med stor text står stegen på en egen rad.
- Hemma (Tobias: "Läget nu kan döpas om till Hemma och visa antal besökare på de olika ställena och temperatur där det finns", och "texten hemma behöver inte skrivas ut"): tre rutor utan rubrik, Jämjö, Lillstugan och Nygatan, med temperaturen och antalet besökare som besöksgivarna ser just nu. Nygatan har ingen innegivare och visar prognosens temperatur ute. Ett antal som inte är färskt visas som "Besök okänt". Drift är ingen ruta längre; en orange rad under Hemma visas bara när något behöver ses över.
- Fonder (Tobias: "jag vill ha en widget som visar hur mycket mina fonder är värda"): kortet Fonder visar värdet och dagens ändring, till exempel "+0,4 % idag · +980 kr", i grönt eller rött, och en affär som väntar på kurs. Ett tryck öppnar Pengar. Kortet står direkt efter Hemma och visas även där det tidigare var dolt; det går att dölja och flytta under Anpassa Idag.
- Sport idag (Tobias: Kommande "ska döpas om till sport och även visa vilken tv-kanal som visar sporten i Sverige. Den ska bara visa dagens sport", och "det måste ju inte vara SVT som sänder, det kan ju vara Viaplay eller något annat"): kortet visar bara dagens matcher och lopp, med kanalen. Utan sport den dagen döljs hela kortet.
- Sport på TV: ett nytt jobb i tillägget läser en gång i timmen vilka matcher och lopp som sänds i svensk tv och strömningstjänster, från startsidan på tvmatchen.nu, och publicerar dem som `sensor.jamjo_sport_pa_tv`. Spelbolag och tv-distributörer tas bort ur kanallistan. Telefonen visar en kanal bara när sändningen börjar nästan samtidigt och gäller samma två lag, eller samma gren, klass och disciplin; passar flera sändningar med olika kanaler visas ingen. Jobbet körs bara när Längd och skidskytte är påslaget.
- Väder (Tobias: "väder där du är ska göras betydligt mer kompakt"): vädret på Idag är en rad med temperatur, väder och plats, dagens lägsta och högsta och ett ord om luften eller en förhöjd nivå av pollen eller UV. Ett tryck öppnar hela prognosen och Pollen & luft.
- Hemma-fliken (Tobias: "sidan Hemma ska visa det ställe man är på när man kommer in på sidan. Om man inte är på något av platserna så ska Nygatan visas"): fliken öppnar på Stugan när telefonen är i Jämjö och annars på Nygatan. Telefonen jämför den position vädret redan läser med de två platserna; bara platsen hålls i minnet, aldrig positionen.
- Klockan är oförändrad.

## 1.0.185

- Bilen rör sig (Tobias 9 december: "jag vill att telefon appen notifierar när bilen börjar flytta sig"): telefonens bakgrundstjänst läser bilens position i Home Assistant en gång i minuten. När bilen har flyttat sig minst 250 m från där den stod kommer en vanlig mobilnotis, "Bilen började röra sig kl. 14:32 från Hem.", en gång per resa. Resan räknas som slut när stereon slutar rapportera eller bilen står still i 15 minuter. Att bara starta motorn ger ingen notis, och en gammal rapport ger ingen notis i efterhand. Notisen har en egen kanal, Bilen rör sig, och öppnar fliken Bil. Koordinater och gatunamn stannar på telefonen.
- Borttaget (Tobias: "ta bort stereo och fjärrstart och wifi länkarna och även sidorna"): raderna Stereon och Fjärrstart och wifi under Bil, sidorna för bilstereon och fjärrstarten, valet Bilstereo i Inställningar, kortet Bilstereo på startsidan och knappen Öppna Bilstereo i Hjälp och prov. Blodsockret till stereon skickas som förut; stereon går inte längre att koppla om från appen.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 185. Klockan är oförändrad.

## 1.0.184

- Allt på (Tobias 9 december: "skulle vilja en Allt på oxå"): belysningskorten på Nygatan och i Jämjö har två lika breda knappar, Allt på och Allt av. Båda frågar först och räknar upp lamporna. Bara lampor som svarar och inte redan står i det läget räknas med, och Leos rum påverkas aldrig.
- Kortare kort (Tobias: "i första läget räcker planritningen", "allt på allt av kan visas hela tiden"): kortet visar rubriken, Allt på/Allt av och bilden. Fler val fäller ut tipsraden och rutorna per lampa.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 184. Klockan är oförändrad.

## 1.0.183

- Belysningskortet (Tobias 9 december: "varför gjorde du denna delen svart?"): kortet är nu ljust som appens andra kort, med vit bakgrund, grön "Allt av" och ljusa rutor. Bara själva kvällsbilden är mörk.
- Utebelysning i Jämjö (Tobias: "du la inte ut den för jämjö (stugan)"): kortet Utebelysning står först på Jämjö-fliken, med samma bild och sken som HA-sidan "Ute i Jämjö". Det har fyra lampor: Altanlampa, Altanslinga, Farstukvist och Groventré. Ett tryck tänder eller släcker, och håller man in kan man dimra. "Allt av" frågar först och släcker alla fyra.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 183. Klockan är oförändrad.

## 1.0.182

- Belysning på Nygatan (Tobias 9 december: "lägg till belysningssidan med planritning som vi byggt i HA även i telefonappen, anpassad för en mindre skärm"): kortet Belysning står först på Nygatan-fliken. Det visar samma planritning och sken som HA-sidan. Ett tryck tänder eller släcker lampan närmast fingret, och håller man in öppnas ljusstyrka och varmt–kallt. Offline-lampor har röd ring. Leos rum visas men går inte att styra. Under planen finns stora rutor per rum. "Allt av" frågar först och släcker de 12 lamporna utanför Leos rum. Telefonen läser lamporna från HA var 15:e sekund medan fliken är öppen.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 182. Klockan är oförändrad.

## 1.0.181

- Nattens ljud (Tobias 8 december: "ta bort natten ljud från blodsocker på översikten", sedan "jag behöver inte ha nattens ljud där alls bättre under inställningar"): raden Nattens ljud, med Spelas nu, står inte längre under blodsockret på Idag och inte heller i nattläget. Den finns nu under Inställningar → Utseende och vardag → Nattens ljud, direkt efter Nattvy. Där finns samma val som förut: Pausa när jag somnar, prova pausen och ljudhistoriken. Stäng går tillbaka till Inställningar. Nattlägets "Spelas nu" mitt på skärmen är kvar.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 181. Klockan är oförändrad.

## 1.0.180

- Idag: blodsockerrutan (Tobias 8 december: "onödigt stor") är nu en rad (Tobias: "Bygg B, en rad"). Värdet och pilen står till vänster, och bredvid står trenden och "mmol/L · 09:37 · 2 min sedan". Rutan är ungefär 60–75 dp hög i stället för cirka 225 dp, ungefär en fjärdedel av förut. Värdet är fortfarande den största siffran på sidan.
- Ett värde som är 12 minuter eller äldre visar "Värdet är 15 min gammalt" i orange i stället för trenden, och efter 20 minuter "Ingen aktuell data". Kanten och värdet blir orange som förut. En tid från notisen står som "notis 09:37". Rubriken BLODSOCKER syns inte längre, men skärmläsaren säger "Blodsocker" först.
- Med stor text på en smal telefon hamnar raderna under värdet. Tidsraden bryts bara efter en mittpunkt, aldrig inne i "2 min sedan".
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 180. Klockan är oförändrad.

## 1.0.179

- Platser och zoner (Tobias 7 december: "definiera zoner … med hjälp av en karta"): under Bil finns en ny rad, Platser. Där visas Home Assistants zoner och ställen där bilen ofta står men som ingen zon täcker, på en karta och i en lista. Ett ställe föreslås när bilen stått där minst tio minuter på minst tre olika dagar under de senaste 30 dagarna.
- Namnge: man ser stoppen på kartan, väljer ett namnförslag eller skriver ett eget, ställer storleken med ett reglage (50–500 m) och sparar platsen som en zon i Home Assistant. "Inte nu" frågar igen om en vecka, "Fråga aldrig" tar bort förslaget. Egna zoner går att byta namn på, ändra storlek på eller ta bort. Zoner från konfigurationsfilen och Hem visas som låsta.
- I resorna får ett stopp på en föreslagen plats en egen rad med knappen Namnge.
- Notisen "Ny plats för bilen?" kommer högst en gång om dagen, mellan 08 och 21, när bilen stått 10 minuter till 3 timmar på en föreslagen plats. Namnet kan skrivas direkt i notisen och sparas då med den föreslagna storleken. Notisen har en egen kanal, Platsfrågor, som går att stänga av.
- Bil: rutan över kartan (Tobias 7 december: "tar upp för stor plats, nästan en tredjedel av kartan") är nu en etikett på en rad (Tobias: "Ja, en rad"): ett grönt P och sedan "Hem · i går 16:51 · 21 h 3 min". Den är bara så bred som texten. Ett långt platsnamn eller större text kan ge en andra rad i stället för att tiden försvinner, men etiketten tar aldrig mer än en fjärdedel av kartan.
- Att skapa, ändra och ta bort zoner kräver att appens konto i Home Assistant är administratör. Annars visas ett felmeddelande. Gatunamn, koordinater och namn loggas aldrig.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 179. Klockan är oförändrad.

## 1.0.178

- Telefonens meny (Tobias 7 december: "Bilsida A + Meny 1"): fem flikar, Idag · Bil · Hemma · Hälsa · Mer. Hemma samlar Stugan, Nygatan och Besök. Mer samlar Sport, Pengar och en ny Kalender.
- Bil: kartan ligger överst, kant till kant, och texten "Parkerad vid …" med tiden sedan står i en ruta ovanpå. På kartan finns knapparna Tidsresa och Kartor. Under kartan visas Idag, Veckan och månaden, staplar för de senaste sju dagarna i stället för dagchipsen, och resorna med stoppen emellan ("Stod vid … · 39 min"). Stereon och Fjärrstart/wifi ligger i ett eget kort.
- Idag har tre nya kort: Bilen (med karta när bilen kör), Läget nu (sex rutor med varningar först) och Kommande. Kommande blandar telefonens kalender, matcher, skidlopp och fondaffärer som väntar. Befintliga installationer får korten efter Blodsocker, och de kort som ersätts döljs en gång. De går att slå på igen under Anpassa.
- Telefonens kalender läses direkt på telefonen efter att man tillåtit det. Man väljer vilka kalendrar som ska synas i Kalender-vyn. Titlar och platser loggas aldrig och lämnar inte telefonen.
- Målservice i Now Bar: en pågående match visas som ett eget kort bredvid blodsockret, med ställningen som chip. Det kan stängas av under Now Bar-inställningarna. Stänger man kortet döljs bara den matchen.
- Sport visar dagar med tider och filter per sport. Hälsa har flikarna Diabetes, Journal och DNA och en karta över de senaste 14 dagarna.
- Klockan vaken och Klockans batteri flyttade från Idag till Systemkontroll. Poddsidan är borttagen.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 178. Klockan är oförändrad.

## 1.0.177

- Önskemål 4 december: "skidskyte verkar få fel tider". IBU märker nästa skidskyttelopp som live ungefär en timme före start, medan loppet ännu står som "Coming up". Tillägget tolkade det som att loppet pågick. Telefonen och dashboarden visade därför Pågår i stället för starttiden, till exempel för herrsprinten i Hochfilzen, som startar 14.15 svensk tid. Nu räknas ett lopp som pågående först när IBU har startat det, och aldrig före sin starttid. Själva starttiderna var rätt: IBU anger dem i UTC och de visas i svensk tid. Telefonen och klockan visar det tillägget skickar och är oförändrade.

## 1.0.176

- Önskemål 4 december: "visar när det är längskidor eller skidskytte i världscupen, VM eller OS … visa svensk tid". Ett nytt jobb läser loppen ur två officiella kalendrar: FIS för längdskidor (världscupen med Tour de Ski, VM och OS) och IBU för skidskytte (världscupen, VM och OS). Det publicerar `sensor.jamjo_vintersport` med loppen för de närmaste två veckorna, startider i UTC och säsongens kommande tävlingsorter. Jobbet körs var trettionde minut och var femte minut kring skidskyttelopp. Om en källa inte svarar behålls det senast lästa schemat och märks som gammalt.
- Telefonen: översikten har ett nytt kort, Längd och skidskytte, och samma schema visas i sin helhet under Matcher. Loppen grupperas per dag (Idag, Imorgon, Lör 5 dec) med starttid i svensk tid, oavsett var telefonen är. Kortet visar även gren, ort och märkning för VM, OS och Tour de Ski, och därunder kommande tävlingar. Ett pågående skidskyttelopp visas som Pågår. Kortet kan flyttas eller döljas under Anpassa översikten, som övriga kort.
- Home Assistant: dashboarden Dagskoll har en ny vy, Vintersport, med samma schema, och Uppdrag har knappen "Längd och skidskytte – kör igen". Klockan är oförändrad.

## 1.0.175

- Telefonens Bil-vy (Tobias 2 december: "välja en historisk resa och då finns det en play knapp som visar resan"): nytt avsnitt Resor. Välj en dag med körning bland de senaste dagarna, eller äldre dagar i en kalender, så listas dagens resor med tid, sträcka och ett namn som "Hem → Örebro" eller "Runda från Hem". Namnen kommer från Home Assistants zoner och telefonens adressuppslag (ort eller gata). Resorna delas där bilen stått stilla mer än tio minuter, som Bilväljarens körtid per dag. En vald resa spelas upp på kartan med play/paus, ett reglage för att spola, hastighet 30–300× och Följ bilen/Hela resan; klockslag och fart visas medan den spelas.
- Både uppspelningen och livekartan kan visas i helskärm; systemfälten döljs och skärmen hålls tänd. Tidsresan med reglaget finns kvar under resorna.
- Loggen säger när en dags resor hämtas (`car_view.trips` med antal), när en resa öppnas eller spelas (`car_view.player`) och när helskärm öppnas eller stängs (`car_view.fullscreen`). Aldrig platser, namn eller koordinater. Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 175. Klockan är oförändrad.

## 1.0.174

- Statusjobbet körs var fjärde sekund och loggade start och klart varje gång, cirka 43 000 poster per dygn i Dagskoll Logg. Nu loggas det bara när det misslyckas eller tar mer än en sekund. Övriga jobb loggar som förut.
- Hör ihop med Dagskoll Logg 0.3.7, som slutar spara Home Assistants rutinuppdateringar och gallrar vanliga poster före telefonens, klockans och bilens.
- Telefonens Bil-vy (Tobias 30 november: "följde den inte bilen i realtid"): Home Assistant skickar bilens nya position direkt till vyn medan den syns, i stället för att vyn frågar var tionde sekund. Frågan finns kvar som reserv var trettionde sekund och tar över om förbindelsen bryts. Bilmarkören glider till den nya positionen i stället för att hoppa. Loggen räknar mottagna positioner (`push_count`) och loggar när förbindelsen kommer och går (`car_view.push`). Hör ihop med Bilväljaren 0.3.90, som skickar positionen var tredje sekund medan bilen rör sig. Klockan är oförändrad.

## 1.0.173

- Telefonens Bil-vy loggar nu vad den visar, så att det går att se i efterhand varför den inte följde bilen. Loggen säger när vyn kommer fram och när den lämnas (med antal hämtningar, misslyckade hämtningar och kartflyttar), vad vyn visar (bilen just nu, senast kända position, reseloggen, reservbrevlådan eller okänd position), varför den inte är live (positionsdelningen av, positionen för gammal, Home Assistant svarade inte eller inga koordinater) och när kartan slutar eller börjar följa bilen, till exempel när någon drar i kartan. Bara slutna koder och positionens ålder i sekunder loggas, aldrig koordinater.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 173.

## 1.0.172

- Telefonens och klockans loggar skickas nu direkt när Home Assistant fungerar igen efter ett avbrott. Tidigare kunde loggarna vänta upp till fem timmar, eftersom väntetiden mellan försöken växer under ett långt avbrott. Nu skickar telefonen så fort Home Assistant svarar på något av appens vanliga anrop, och en kö som stått still försöker igen inom en kvart på telefonen och inom en timme på klockan. Den extra omstarten sker högst var femte minut.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 172.

## 1.0.171

- Telefonen skickar nu varje ny blodsockermätning krypterat direkt till den kopplade bilstereon på det lokala nätet (Bilväljaren 0.3.53), så att stereon visar värdet även när Home Assistant är nere. Telefonen kontrollerar först att det är den kopplade stereon som svarar.
- Reservbrevlådan: telefonen kopplas till Dagskoll reserv med en länk eller QR-kod (dagskoll://reserv…) utan att någon nyckel skrivs in, och kan kopplas bort under Inloggningar. Telefonen lämnar sedan stereons del av nyckeln till bilstereon. När Home Assistant inte svarar visar Bil-vyn stereons senaste position från reservbrevlådan ("Från reservbrevlådan · senast …"), och aviseringen och Systemkontroll berättar vad Nygatan-Pi:n ser: om nätet hemma fungerar och det bara är HA-datorn som inte svarar, om nätet i Jämjö inte går att nå, eller om även Nygatan-kontrollen är tyst.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 171.

## 1.0.170

- Fonder och börser visar nu senast hämtade värden även när Home Assistant inte svarar, också efter att appen startats om. Uppgifterna märks tydligt, till exempel "Senast uppdaterad tis 17 nov 21:40 – Home Assistant svarar inte", och visas aldrig som aktuella. Om inget har sparats än står det att inga fond- eller börsdata finns sparade på telefonen. Sparade uppgifter ligger bara i appen, rensas vid byte av Home Assistant-token och används högst en månad.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 170.

## 1.0.169

- När Home Assistant inte går att nå (som under de senaste dagarnas avbrott) försöker telefonen inte längre ansluta var 30:e sekund i all oändlighet. Väntetiden växer stegvis upp till 15 minuter och börjar om direkt när HA svarar igen eller telefonen byter nät. Blodsockret hämtas och visas precis som förut och väntar aldrig på HA; temperaturen hämtas nu i en egen slinga.
- Loggen fylls inte längre av samma fel om och om igen: första felet sparas, sedan en sammanfattning i timmen och en rad när kontakten är tillbaka, så att äldre loggar finns kvar efter ett långt avbrott. Kritiska händelser (krascher) synkas direkt till disk.
- Temperaturerna i aviseringen och Now Bar visar hur gamla de är när HA inte svarar, till exempel "Inne: 21°C (2 tim)".
- Varningen om att HA inte svarar berättar sedan när kontakten saknas, och appen påstår inte längre att HA nås via lokalt nät.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 169.

## 1.0.168

- Bilvyn i telefonen: kartan uppdaterar sig själv. Bilens markering flyttas utan att kartan laddas om, zoomen behålls och vägen bilen kört medan vyn är öppen ritas som en linje. Kartan följer bilen tills du själv drar i den; knappen Följ bilen slår på följningen igen. När bilen rapporterar läses positionen var tionde sekund, annars var trettionde.
- Bilvyn visar klockslaget för den senaste positionsrapporten, till exempel "Senaste positionsrapport: i dag 14:32:05".
- Rättat: telefonen väntade på status "live" men Bilväljaren skickar "active". Därför stod det alltid "Senast kända position" även när bilen rapporterade. Nu står det "Bilen just nu".
- Bilvyn behåller positionen som visas om Home Assistant svarar utan koordinater strax efter en omstart.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 168.

## 1.0.167

- Bilvyn i telefonen har ett nytt blad, Fjärrstart av stereon: en guide för ett ESP32-kort som startar stereon via Home Assistant när bilen står hemma (hur det fungerar, inköpslista, inkoppling och kontroller med bockar) och en wifi-mätare. Sitt i bilen, tryck Starta mätningen, så mäter telefonen hemmanätets signal i 30 sekunder och säger om kortet kommer att nå det. Det svagaste värdet avgör och sparas.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 167.

## 1.0.166

- Diagnosloggen på telefonen och klockan tvingar inte längre en disksynk för varje rad. Raden skrivs fortfarande direkt till filen, så en appkrasch tappar inget; varningar och fel synkas direkt och övriga rader högst var 30:e sekund. Det sparar lagringsslitage och batteri.
- Publiceringen till release-förrådet försöker nu verkligen igen (upp till sex gånger) när ett annat flöde hunnit före.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 166.

## 1.0.165

- Telefonen läser bara de Home Assistant-värden den visar (stugan, nätverket, vädret och fonderna, cirka 60 enheter och 44 kB) i stället för hela listan med cirka 500 enheter och 900 kB vid varje bakgrundskontroll. Om HA inte kan ta fram urvalet används hela listan som förut.
- Dexcom-lösenordet och HA-nyckeln skickas till klockan bara när de ändrats, när en annan klocka kopplats in, när klockan ber om dem eller var sjätte timme, i stället för med vartenda blodsockervärde. Klockan ber själv om dem när den saknar rätt version (till exempel efter en ominstallation).
- Nedladdade uppdateringsfiler städas bort: installerade telefonversioner, ersatta versioner, filer äldre än en vecka och avbrutna nedladdningar.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 165.

## 1.0.164

- Blodsocker på telefonen: när Dexcoms pil inte känns igen och Share har samma mätning visas Share-värdet med sin pil (även på klockan); en okänd pilbild loggas högst en gång i timmen utan värden. Ett oförändrat värde som Dexcom publicerar igen i sensorns takt blir inte längre gammalt efter 12 minuter. Aviseringsläsaren ber om att kopplas in igen när den tappat kontakten.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 164.

## 1.0.163

- Klockan visar inte längre ett gammalt blodsockervärde som aktuellt: efter 12 minuter står värdet med ~ men utan pil, förändring och färg, och efter 20 minuter visas --, på appen, urtavlan och brickan. Brickan byter själv även utan ny uppdatering.
- Ett nyare molnvärde ersätter alltid det som visas; ett telefonvärde stoppar bara molnhämtningen tills nästa sensorvärde väntas.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 163.

## 1.0.162

- Telefonen aviserar bara telefonens uppdateringar; klockan uppdaterar sig själv sedan 159. Installation på klockan från telefonen finns kvar som extraval i uppdateringscentret (nyinstallation, reparation, första urtavlan) och söker bara efter klockan när valet öppnas.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 162.

## 1.0.161

- Klockans självuppdatering kör en kontroll åt gången och tar aldrig bort en fil som används; ett nytt tryck på Sök nu avbryter inte en pågående nedladdning. Första försöket mot 160 misslyckades när två kontroller överlappade. Loggen visar version och utfall.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 161.

## 1.0.160

- Provrelease för klockans självuppdatering: inga funktionsändringar i tillägget, telefonen, klockan eller urtavlan. En klocka med 159 ska hämta och installera 160 själv.

## 1.0.159

- Klockan kan uppdatera Dagskoll själv, utan telefonen: den läser den publicerade versionsfilen var sjätte timme, kontrollerar kontrollsumma, version och signering och installerar tyst, klockappen först och sedan en redan installerad urtavla. Ägaren tillåter Installera okända appar för Dagskoll en gång (håll på tiden, tryck på versionsraden, Tillåt). Telefonens ADB-installation finns kvar.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 159.

## 1.0.158

- Telefonen får Fejka position under Inställningar → Verktyg: kartan visar den riktiga positionen, ett tryck väljer en annan plats och telefonen rapporterar den till andra appar tills den stängs av på skärmen eller i den varaktiga aviseringen. Kräver att Dagskoll väljs som app för simulerad plats i Utvecklaralternativ. Inga koordinater loggas eller skickas till HA.
- Tilläggets funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 158.

## 1.0.157

- Tilläggets standardinställningar innehåller inte längre några personliga uppgifter (namn, telefoners MAC-adresser och nätverksnamn, adress, hämtnings-id, hus-id och fondinnehav). Dessa filer kopieras till ett publikt repo vid varje release. Befintliga installationer behåller sina sparade inställningar; en ny installation fyller i uppgifterna under tilläggets Konfiguration. Ändringsloggen är rensad på samma uppgifter. Telefon, klocka och urtavla är oförändrade mot 156.

## 1.0.155

- Telefonens Now Bar och klockan behåller en nyare lokal Dexcom-snapshot när en äldre Share-snapshot har annat värde eller annan trend, även inom 90 sekunder. Värde och pil väljs tillsammans; aviseringstid anges fortsatt som okänd mättid. Ett nytt molnprov med senare mättid får fortfarande ta över.
- En närliggande Share-mättid används för en lokal avisering bara när både värdet och trendpilen stämmer överens. Ingen trend beräknas från skillnaden mellan två visade tal, och källa, konto, ålder och skydd mot gamla svar behålls.
- Separat HA-rättning: jamjo_funds 1.0.7 återställer measurement-klassning för nio befintliga statistikserier. Inga fondvärden, transaktioner eller historik tas bort. HA-installationen verifieras separat från Android-publiceringen.
- Tilläggets övriga funktioner är oförändrade; sista versionsnumret samordnar klientreleasen 155.

## 1.0.154

- Hjälp och prov ger stegvisa guider, lokala egna provmarkeringar och automatiska läskontroller av HA, bilposition, reselogg och stereostatus. Automatiska resultat hålls skilda från verkliga handhavandeprov. Nattvy ingår inte i provlistan.

- Bilkartans tidsreglage visar valt datum och klockslag, har 15-minuterssteg och val av exakt datum/tid. Vald historisk tid ligger still när ny data hämtas.
- Senast kända bilposition gäller fram till nästa registrering. Visar registreringstid, hämtningsfel och avkortad historik utan att använda en gammal punkt över en avsiktligt utelämnad historikdel.
- Samlar telefonens inställningar under Utseende och vardag, Anslutningar samt Uppdatering och felsökning. Befintliga inställningar och systemkontroll finns kvar.
- Förbereder kontrollerad omkörning av HA-metadatapublicering från ett verifierat lyckat huvudgrensbygge, med skydd mot äldre metadata över en nyare release.
- Separat förberedda loggkomponenter: HA-integration 1.4.4 för LLM-plattformsupptäckt och loggtjänst 0.3.6 för progressiva återförsök och faktisk historiktäckning. Installation och publicering verifieras separat.

## 1.0.153

- Telefonens Bil-vy får en tidsresa: dra reglaget bakåt (dygn, vecka eller månad) och kartan visar var bilen var då, med resan fram till dess. Under kartan visas kilometer och körtid i dag, i veckan, i månaden och i år. Uppgifterna kommer från Bilväljarens reselogg i HA (integration 1.3.30). Tillägget i HA är oförändrat i övrigt.

## 1.0.152

- Telefonens Hem får valet Bil bredvid Stugan och Nygatan: bilens position eller senast kända position på en karta, med ålder, källa (stereons GPS eller telefonen) och noggrannhet, och en knapp som öppnar platsen i Kartor. Tillägget i HA är oförändrat i övrigt.

## 1.0.151

- Telefonen får en Bilstereo-vy med checklistan för bilen och bilstereons status: direkt från Bilväljaren när telefonen och stereon är på samma nät (telefonens hotspot eller stereons Wi-Fi), annars från HA-entiteten sensor.bilvaljaren_stereostatus. Koppling med en sexsiffrig kod från stereon; nyckeln sparas krypterat och skickas aldrig igen. Inga blodsockervärden visas. Tillägget i HA är oförändrat i övrigt.

## 1.0.150

- Telefonens besökshistorik visar diagram i stället för en lista: besök per vecka per plats, tid per plats och ankomsttid på dygnet. Pågående besök visas fortfarande som text. Tillägget i HA är oförändrat i övrigt.

## 1.0.149

- Skiljer användbar delvis målservice från fullständig förlust av färska liveresultat. Felaktiga källor och gammal data visas fortfarande tydligt.
- Begränsar återförsök per trasig resultatkälla och bevarar 429-väntetider, så friska källor kan fortsätta uppdateras.
- Anger fasta källkoder i HTTP-diagnostik utan att spara adresser, nycklar eller svarsinnehåll.
- Skiljer avsiktligt begränsade arkivsökningar från driftfel och visar delvis status på svenska i HA.
- Telefonens socketlogg skiljer avsiktlig stängning från verkligt anslutningsfel och undviker dubbla fel-/varningsposter.
- Klienternas historiska bortfallsräknare får en varaktig baslinje; verklig ökning, återställning eller osäker räknare rapporteras separat.

## 1.0.148

- Tolkar officiella curlingkällans blanksteg i tomma omgångsrutor utan att skapa nollpoäng eller släppa poängkontroller.
- Binder Curlits återanvända spelnummer till session och bana så att en ny match inte ärver en äldre matchs historik.

## 1.0.147

- Samma kommande match visas en gång i översikten. Matchlistorna delar en stabil identitet, även vid säkert verifierade käll- och starttidsändringar.
- Gamla eller obekräftade matchposter visas separat med verklig källålder och behandlas inte som verifierad pågående match.
- Fullständig matchsökning får en egen tidsgräns och långsamma Text-TV-sidor hindrar inte friska sidors uppdateringar.
- Matchläget levereras med MQTT-kvittens och skickas om efter återanslutning. Telefonen läser aktuellt läge direkt när anslutningen kommer tillbaka.
- Curling kan få poäng och omgångar direkt från World Curlings officiella resultatflöde, bundna till verifierat spelschema och tävlingsklass.

## 1.0.146

- Automatiska rapporter av samma typ skickas en i taget så samtidiga versionskontroller bekräftas korrekt.
- Wi-Fi-integration 1.5.1 läser HA:s aktuella enhetsregister utan deprecationsvarning för vanliga lampenheter och behåller avgränsningen för äldre sammansatta enheter.

## 1.0.145

- Automatisk nattvy på Nygatan vid trådlös laddning mellan 20.00 och 06.00. En separat nattstart fungerar med Samsungs rutiner även när Dagskoll inte är öppen; telefonens vanliga sidor visas inte över låsskärmen.
- Nattvyn har en knapp för att släcka de verifierade SmartThings-lamporna på Nygatan. Otillgängliga lampor redovisas, och en oklar leverans skickas inte om automatiskt.
- De ägarbekräftade dubbletterna på Besök kan visas som en person med gemensam historik. Originalprofiler, platskopplingar och besöksperioder bevaras.

## 1.0.144

- Now Bar kan visa samma nyligen lästa glukosnotis som appen, med tydlig ~-markering när mättiden saknas. Gamla och ogiltiga värden begär fortfarande ingen livevisning.
- Inställningssidan visar den verkliga orsaken till utebliven livevisning och skiljer appens begäran från Androids svar.
- Dubbla trendpilar känns igen även i aviseringen och blodsockerkortet.

## 1.0.143

- Blodsockret får första platsen och ett större kort i telefonens översikt. Steg visas som siffror utan ring, målprogress eller varv.
- Besök får en egen ikon i bottenmenyn och en gemensam personlista med platsfilter. Samma person upprepas inte under varje plats; olika HA-profiler med samma namn skiljs åt med sina platskopplingar.
- Ett nytt val för Samsung Now Bar visar blodsocker och trend genom Androids offentliga stöd för liveaviseringar. Gamla eller osäkra mätuppgifter markeras tydligt och begär inte livevisning.
- Bottenmenyn anpassar antalet rader till skärmbredd och textstorlek. Historik, personkopplingar, steginsamling och övriga inställningar bevaras.

## 1.0.142

- Väntande hockeymatcher med en verifierad starttid ger inte längre falska resultatfel före matchstart. Saknade resultat efter matchstart rapporteras fortfarande.
- Verifierade WebSocket-anslutningar med HTTP 101 loggas som lyckade. Riktiga HTTP- och nätfel behåller sina varningar.
- Upptäck och Släktträd behåller hela innehållet i appen, medan HA sparar status och mindre metadata i historiken.
- Fondgivarnas statistik behåller samma identiteter, valuta och mätklass utan den inkompatibla monetärklassen. Saknad uthyrningsstatus visas som okänd.

## 1.0.141

- Telefonen får en besökssida för Nygatan, huvudbyggnaden i Jämjö och Lillstugan, med historik för vald person.
- HA använder ett gemensamt besökarregister mellan platserna och sparar personbesök separat från enhetsantal och ankomstnotiser. Okänd närvaro vid avbrott visas som okänd.

## 1.0.140

- Loggöverföringen visar kontrollerad felklass och vilket steg som misslyckas vid teknisk felsökning. Nycklar, logginnehåll och felmeddelanden skrivs inte ut.
- Behörig lokal felsökning kan starta ett begränsat nytt försök för enbart loggkön. Sparade poster och övriga bakgrundsjobb bevaras.

## 1.0.139

- Lyckad loggöverföring med fler poster i kön fortsätter utan att räknas som nätfel. Telefon och klocka får begränsade uppladdningspass och behåller endast okvitterade poster.
- HA får säker driftstatus för telefonens och klockans loggkö: antal, senaste försök och leverans samt kontrollerad felstatus. Inga hälsovärden eller nycklar ingår.
- Appen läser den separata kvittensen för automatiska statusrapporter och inväntar att HA har sparat dem. Det minskar onödiga kontrollanrop.

## 1.0.138

- Gamla matchrader som blivit inaktuella driver inte Målservice till tätare hämtningar.
- Tolv gamla MQTT-annonser för fondportföljen tas bort eftersom HA-integrationen redan sköter sensorerna. Befintliga sensorer, historik och fondkontroller bevaras.

## 1.0.137

- Telefonens Morgon-TV-status godtas även när äldre appar utelämnar tomma tidsfält.
- Målservice hämtar Allsvenskan enligt dess egna matcher. Curling och andra livesporter orsakar inte längre täta fotbollshämtningar; källans väntetid efter 429 behålls.
- Saknade numeriska värden visas som okända i HA utan konverteringsfel. Giltiga nollvärden bevaras.

## 1.0.136

- AI-granskningen går igenom alla tillgängliga ERROR- och CRITICAL-poster i det låsta dygnsintervallet, grupperar upprepningar och bedömer varje feltyp.
- Appen visar hur långt granskningen kommit och hur många feltyper som återstår. Ett nytt uttryckligt tryck kan fortsätta efter senast kvitterade sida när en körning avbrutits eller AI-gränsen nåtts.
- De högst prioriterade förbättringsförslagen visas med kontrollerade åtgärdsknappar. Ändringar kräver din bekräftelse. Långa granskningar fortsätter i HA även om appens väntetid går ut.

## 1.0.135

- Loggförslag visar varför en direktåtgärd finns, redan är löst eller behöver undersökas manuellt. Åtgärdsplanen går att läsa även när ingen direktknapp finns.
- Verifierad Recorder-varning för matchsensorn får en särskild åtgärdsknapp. Appen kräver bekräftelse på att framtida HA-historik för sensorn stoppas och HA startas om kort. Livevisning och äldre historik behålls.
- Beständig åtgärdskvittens följer konfigurationskontroll, omstart och faktisk verifiering. En kontroll av osäkert resultat skickar aldrig om ändringen.

## 1.0.134

- Telefonappen visar HA:s loggförslag med prioritet, stöd i loggposter och verifieringssteg. Granskning kan startas manuellt i appen.
- Kontrollerade åtgärder erbjuds som särskilda knappar när HA godkänt en aktuell åtgärd. Samma förfrågnings-ID används för osäkra kvittenser utan automatisk omkörning.
- HA granskar det senaste dygnet varje morgon klockan 08.00 svensk tid via ett separat läsande MCP-underlag. AI tillämpar inga åtgärder automatiskt.

## 1.0.133

- Giltig lokal standardadress för loggmottagningen så att HA:s URL-validering tillåter start direkt efter uppdatering och nyinstallation.
- Starkare maskering av sammansatta lösenords- och nyckelfält i driftloggar och MCP-svar.

## 1.0.132

Gemensam driftslogg för telefon, klocka och HA: bakgrundsjobb, kommandosteg,
MQTT, SSH, HA-anrop och processfel får strukturerade loggar till Dagskoll Logg.
Lokal begränsad kö med återförsök och kvittens efter lagring. Inga lösenord,
hälsovärden, kommandopayloads eller svarstexter ingår i dessa händelser.

## 1.0.131

- Telefonens förklaring till Dagens citat går att skrolla även med lång
  text och stor textstorlek. Stäng och Nytt citat ligger kvar åtkomliga,
  och nästa citat öppnas från början.

## 1.0.130

- En äldre sparad curlingförhandsrad känns igen när officiellt schema införs.
  Samma match visas en gång med bevarad identitet; äldre tomma dubbletter
  återkommer inte som falskt gamla matcher. Verkliga resultat och historik
  bevaras.

## 1.0.129

- Starten väntar på kompletta MQTT-uppgifter och försöker ansluta igen vid
  tillfälliga brokerfel. Viktiga MQTT-besked köas med QoS 1 och bekräftelse;
  befintliga beständiga kommandokvitton förhindrar återexekvering.
- Curling-EM får verifierade datum, dam-/herrklass och starttider från
  World Curlings officiella schema. Text-TV-resultat kopplas till rätt match;
  oklara datum blir inte automatiskt dagens matcher.
- Telefonens glukosnotis markerar gammalt efter 12 minuter och visar inget
  aktuellt värde efter 20. Telefonhistorik och klockcache skiljs per konto,
  med bevarad äldre historik och skydd mot sena svar efter kontobyte.
- Glooko avvisar NaN/oändliga tal och ogiltig JSON. Den sista avstängda
  Guardian-grenen och dess inställning tas bort från Upptäck.
- Pi-schemats sparande läses tillbaka och ger felbesked även vid timeout.
  TV-styrningen visar slutresultat/fel och skyddar mot sena kommandosvar.
- Wear använder stabil Health Services 1.1.0. Inga breda SDK- eller
  byggverktygsbyten ingår i denna rättningsrelease.

## 1.0.128

- Nyheter, skvaller och nättrender borttagna från telefon och HA: inga
  hämtningar, AI-körningar eller aviseringar. Gamla MQTT-entiteter tas bort.
- Curling för Sveriges matcher via SVT Text, med poänghändelser och eget
  sportval. Befintliga installationer får curling aktiverat en gång.
- Hockeyns kommande matcher visas sju dagar framåt. En avslutad match får
  inga nya härledda spelhändelser av ändrade perioduppgifter.

## 1.0.127

- Breddade batterifält i urtavlan så att hela 100 % ryms även med
  Samsung-teckensnittet på Watch6. Samma större sifferstorlek behålls.

## 1.0.126

- Urtavlan följer klockappens layout med större glukos, separat trendpil,
  mätålder bredvid tiden, större steg och batteriprocent med enhetsikoner.
- Glukos och mätålder behålls i always-on; perifer information döljs där.
- Vädret skiljer avstängd plats från saknad position och erbjuder valfri
  bakgrundsplats för begränsade väderuppdateringar med appen stängd.

## 1.0.125

- Dagskoll får en separat Watch Face Format-urtavla som installeras utöver Wear-appen och kan väljas i Wear OS urtavleväljare. Den kräver Wear OS 4 eller senare och använder befintliga datakällor, med minimal always-on-visning.
- Telefonens uppdateringscenter kan installera/reparera klockapp och urtavla i rätt ordning. Varje paket kontrolleras mot hash, signering, paket och version; delvis installation och val av aktiv urtavla redovisas var för sig.
- Installerad urtavleversion rapporteras separat till telefonen och HA. Versionskontrollen räknar inte en saknad eller okänd urtavla som färdiginstallerad.
- Klockans cachebaserade komplikationer får uppdateringssignaler från nya mätningar samt tidsberoende glukosålder och giltighet. Begränsad bakgrundshämtning fungerar utan att huvudappen är öppen; platsbegränsningar ger tydliga tomlägen.
- Alla tre Androidpaket publiceras tillsammans först efter Googles officiella WFF-schema- och minnesvalidering. Befintlig appdata bevaras vid uppdatering.

## 1.0.124

- Morgon-TV kl. 06 använder Tobias telefon hemma på verifierat Nygatan-nät och svensk arbetsdagskalender. Helgdagar, jul-/nyårs-/midsommarafton och egna lediga datum hoppas över. Det äldre upplåsningskravet tas bort. VPN-nätval, begränsade återförsök och bekräftad uppspelning får tydliga utfall.
- Telefonen kan nollställa aktuell AI-kvot och behålla vald gräns. Dagens verkliga användning och felpauser bevaras; nollställningen bekräftas mot servern och startar ingen AI.
- Fråga om Dagskolls status från Systemkontroll. Svaren bygger på begränsad sparad driftmetadata, kan återanvända ett färskt identiskt svar och utför inga styråtgärder. Samma senaste svar visas i HA.
- Fondvyn skiljer bekräftad fondkurs/NAV med kursdatum och källa från preliminär börsindikator. Fondhanteringen reserverar väntande försäljningar och avvisar ogiltiga tal. Core-fondintegration 1.0.6 bevarar verifierade kurser över omstart med tydlig gammal-status.
- AI-nätåtgärder kräver exakt visat förslag, mål och åtgärd. Avsikt och spärr sparas före SSH; osäkra resultat återkörs inte. HA får ett särskilt godkännandekort i stället för generiska knappar.
- Nyhetsschemat överlever omstart och avbrott under körning. Väder och bokningar redovisar partiella fel, och senaste verifierade börs-/vädersvar finns kvar på disk. Matsedelns befintliga flöde kopplas in med giltiga erbjudandedatum.
- Stegsynk använder källrevision, telefonens Dexcom-läsning samordnas och startup-vakenlåset släpps efter synken. Statusuppdateringar glesas ut efter synlig vy. Klockans presentation samordnar värde, ålder och gammal data utan nya täta hämtningar.

## 1.0.123

- Systemkontroll i telefonen visar Dagskolls använda och återstående AI-anrop samt dygnstaket från AI-tjänstens verkliga räknare. Användaren kan spara ett tak på 1–200; standard är fortsatt 40. Misslyckade startförsök ingår och räknaren följer svensk kalenderdag.
- Gränsändringar bevarar förbrukning och felpauser. Inställningar och statistik startar inga AI-anrop. Senast bekräftade uppgifter märks som gamla vid avbrott, och en ny gräns visas som sparad först efter bekräftelse och återläsning.
- Samma räknare visas i Home Assistants Dagskoll-dashboard.

## 1.0.122

- Nyheternas sparade hämtningsintervall och HA-val stödjer nu 180 minuter. Schemalagda fel behåller det valda intervallet, så sparsamt AI-läge inte övergår i minutvisa försök. Manuella uppdateringar fungerar fortsatt.
- Codex-anslutningen respekterar säkra väntetider för upptagen tjänst, dygnstak och felpaus. Ett upptaget AI-anrop lämnar citatet och dess historik kvar och använder tjänstens väntetid inför nästa försök.

## 1.0.121

- Nyhetsflödet skiljer Geminis saknade webbsökning från verkliga hämtningsfel. Vanliga nyheter kan uppdateras även när skvaller och viralt saknar stöd; omöjliga sökningar orsakar inga minutvisa återförsök.
- Telefonen visar vilka kategorier och AI-fördjupningar som inte stöds av den valda anslutningen. Sparade poster och färdiga fördjupningar behålls med sina ursprungliga datum. Leverantör, API-nycklar och betalda funktioner ändras inte.

## 1.0.120

- Målservice kan återhämta anslutningen utan att vänta på en ny matchrevision. Sena svar får inte återställa ett nyare anslutningsfel eller skriva över nyare resultat.
- SVT, SweHockey och CEV bevarar HTTP 429 och Retry-After genom sina källadaptrar. Övriga källor fortsätter och sparade matcher behåller sina verifieringstider. SweHockeys nya matchkort kan läsas.
- Fondkurser hämtas med högst fyra samtidiga anrop och kortare tidsgräns. En reservkälla används endast med matchande ISIN och SEK; NAV, datum och saknade värden valideras.
- Tillfälliga fondfel behåller senast giltiga kurs med tydlig märkning i app och widget. Ofullständiga portföljer ger inga påhittade totaler. Dagsbelopp beräknas från föregående värde och blandade kursdatum hålls isär.
- Fondintegrationen i HA Core försöker automatiskt igen efter 1–15 minuter vid fel; lyckad hämtning behåller sex timmars intervall. Samtidiga uppdateringar slås ihop.
- Systemkontrollens rubrik får full bredd. Citatets gamla fel rensas efter lyckat återförsök och texterna om Geminis gratisläge förtydligas.

## 1.0.119

- En giltig morgonstart skrivs inte över med nästa dags alarm när appen öppnas strax efter kl. 06.00. Samma upplåsningskrav och tvåminutersgräns gäller.
- Varningen för saknat eller gammalt blodsocker använder samma lokala Dexcom-/Share-källval som appen. Varningsgränserna är oförändrade.
- Börsuppgifter som inte kunde uppdateras märks som sparade i Börser, Översikt, Fonder och Systemkontroll, med bevarade kurser och källtider.
- USB-diagnostik visar anslutningsstatus utan nycklar, kontouppgifter eller hälsovärden.

## 1.0.118

- Säker återinloggning för Home Assistant och Dexcom Share efter telefonbyte. Saknade och oläsbara uppgifter visas tydligt; övriga inställningar och historik bevaras.
- Telefonens HA-anrop använder betrodd HTTPS utan omdirigeringar. Samordnad anslutningskontroll förbrukar inte det efterföljande HTTP-anropets tidsbudget.
- Bakgrundssynk startar även om aviseringsbehörigheten nekas. Health-läsningar vid aktivitetsstart samordnas och avbrutna behörighetskontroller följer livscykeln.
- Bakgrunden slipper läsa tillbaka hela glukoshistoriken efter varje lagring och dubbeluppdaterar inte snabbwidgetarna.
- Steg- och fondwidgetar kan ta emot nya cachevärden även under en pågående widgetsession. Nyligen hämtade fonddata återanvänds.
- Låsskärmens bildarbete flyttas från huvudtråden, uppdateringar samordnas och stora foton avkodas i anpassad storlek.
- Saknade steg och saknad innetemperatur visas som okända värden. Oanvänd kod med inbyggda standarduppgifter är borttagen.

## 1.0.117

- Telefonappen fortsätter att fungera när Samsung Healths grundinställning inte är slutförd eller behörighetskontrollen misslyckas, i stället för att krascha vid start.
- Saknade steg förblir okända och befintlig cache bevaras. Avbrutna läsningar följer aktivitetens livscykel.

## 1.0.116

- Morgon-TV kan med användarens tillåtna användningsåtkomst kontrollera Androids sparade upplåsningar mellan kl. 05 och 06 vid alarmet. En upplåsning missas därmed inte enbart för att appen varit avslutad eller Android fördröjt systemhändelsen.
- Telefonen visar tillståndet för användningsåtkomst i morgonschemat. Kontrollen sker vid alarmet, utan ny bakgrundspollning. Upplåsningar efter kl. 06 eller före aktuell telefonstart räknas inte.

## 1.0.115

- Citat som redan har skapats eller granskats sparas mellan AI-försöken, även efter omstart. Kvotfel under granskning eller förklaring börjar inte längre om från början.
- Högst fyra citatförslag granskas per försök för att hushålla med gratiskvoten. Samma källkontroll och förklaring krävs; ingen lokal citatreserv används.
- Gemini-anslutningsfel visas med en begriplig orsak och fem minuters återhämtningstid. Felorsaken visas direkt i telefonens och HA:s citatkort.
- Knappen Nytt citat kontrollerar att Dagskolls uppdragstjänst är tillgänglig innan kommandot skickas.

## 1.0.114

- SVT-kontroller visas också på Översikt: fyra kanaler till Kök på Nygatan, spela/pausa/stoppa, anslutningsstatus och kopierbar Cast-logg.
- Morgonschemat kan öppnas direkt i kortet. Båda vyerna använder samma Cast-anslutning och schemainställningar; visning av kortet startar ingen sökning.
- Kortet läggs efter dagens citat även hos befintliga installationer, med bibehållen inbördes ordning på andra kort. Det kan flyttas eller döljas i Anpassa översikten.

## 1.0.113

- Morgon-TV kl. 06 på vardagar kräver en registrerad upplåsning av Tobias telefon mellan kl. 05 och 06 samma morgon, utöver Nygatans lokala Wi-Fi och verifierad köksskärm.
- Utan upplåsning startas ingen Cast-tjänst. Gårdagens upplåsning, en tidigare telefonstart och upplåsning efter kl. 06 räknas inte. Orsaken visas under senaste försök.
- Upplåsningar registreras via Androids systemhändelser i befintlig appprocess; inga nya bakgrundstjänster, platsanrop eller återkommande kontroller.

## 1.0.112

- Telefonens Cast initieras vid appstart, innan aktivitetsåterupptagning. Sökning vid kanalval följer nu anslutningen tills sessionen är klar eller tidsgränsen nås.
- Misslyckad Cast-anslutning till Kök frigör den gamla enhetsmarkeringen så att ett nytt försök kan starta en ny session. Sena frånkopplingshändelser från den tidigare sessionen ignoreras.
- Större knapp för anslutningsfel och Cast-logg, med fler steg i anslutningsförloppet.

## 1.0.111

- Telefonen har ett av/på-schema för SVT 1 på Kök på Nygatan, måndag–fredag kl. 06.00 svensk tid. Aktiveras i Nygatan-vyn med Androids tillåtelse för exakta alarm.
- Endast en kort väckning per vardag. Telefonen måste vara på lokalt Wi-Fi och verifiera rätt Hub innan Cast startas. Ingen GPS, ständig sökning eller senare start när man kommer hem.
- Senaste resultat och nästa försök visas i appen. Schemat återställs efter omstart/uppdatering; dubbla och försenade alarm ignoreras. Avstängning stoppar kommande starter utan att stoppa pågående TV.
- Manuell SVT-Cast i 110 är nu bekräftad fungerande av användaren. Den nya schemastarten med låst fysisk telefon behöver verifieras efter installation.

## 1.0.110

- Rättar den felaktiga Cast-vägen i 109: telefonen styr Kök på Nygatans lokala Wi-Fi direkt. HA i Jämjö är inte inblandat. Hubben väljs med verifierat Cast-id, aldrig enbart namnet Kök.
- SVT använder HLS med fMP4-format och provar DASH en gång om laddningen avvisas. Spelarstatus kommer från mottagaren; gamla fördröjda, ovillkorliga spelbekräftelser är borttagna.
- Sökning sker endast vid kanalval och har tidsgräns. Fel och anslutningsförlopp syns i vyn. Paus/spela/stopp har tillgängliga etiketter.
- Nätåtkomst, enhetsidentitet och fyra strömadresser kontrollerade. Verklig SVT-uppspelning på Hubben återstår: användaren ville behålla pågående Spotify.

## 1.0.109

- Nygatan: SVT-kanaler och uppspelningskontroller går via Home Assistant till det fasta Cast-målet Kök. Telefonen behöver inte längre upptäcka Nest Hub över ett separat Wi-Fi-nät.

## 1.0.108
- Telefonen delar den stora Home Assistant-tillståndshämtningen mellan hem, väder och ekonomi.
- Uppdateringar begränsar samtidiga datakällor för jämnare belastning på HA.
- Steg läses högst var femtonde minut i bakgrundstjänsten; live-resultat pollas var femte minut utanför matchfönster och var trettionde sekund nära match.

## 1.0.107
- Citat visar den konkreta orsaken när Gemini-kvoten är slut och behåller föregående citat.
- Dygnskvot pausar nya AI-anrop till nästa midnatt i Stillahavstid. Citatets väntetid sparas även vid omstart.
- Tillfälliga serverfel visas separat och leder inte till upprepade citatförsök.

## 1.0.106
- Mindre AI-indata utan borttaget underlag: kompakt JSON och gemensam k?llbakgrund per nyhetsomg?ng.
- Forskningsf?rklaringar ?teranv?nds upp till sju dagar endast n?r hela underlaget, modellen och instruktionerna ?r of?r?ndrade. Nya k?llor kontrolleras som tidigare och f?rklaringens ursprungliga datum beh?lls.
- Citatens separata granskning, modell och svarsl?ngder beh?lls.

## 1.0.105
- Gemini som valbar AI-tj?nst f?r analyser, citat och sammanfattningar, utan extra process p? HA.
- Kvotfel pausar Gemini-anrop i en timme; ingen automatisk ?verg?ng till en annan tj?nst.
- Webbs?kning och webbaserade f?rdjupningar st?ds ?nnu inte i Gemini-l?get.

## 1.0.104
- Citatgranskningen jämför svensk översättning med originaltext och begär mer precisa källor. Avvisade förslag och motiveringar sparas inför nya försök.
- Telefonen skiljer ett avvisat citat från uteblivet leveranskvitto och läser om citatets detaljer även när bytet misslyckas.
- Spelas nu flyttat direkt under tiden i båda nattvyerna. Större, centrerad text med fortsatt dämpad färg.

## 1.0.103
- Godkänd klocklayout med tunnare stegring, månfassymbol och soluppgång/solnedgång direkt i huvudvyn.
- Batteriikon och procent på samma rad. Tid och blodsocker något mindre; breda värden anpassas utan överlapp.
- Månfasikonen visas även i telefonens väderkort och klockans detaljvy. Always-on behåller endast blodsocker, trend och ålder.

## 1.0.102
- Wi-Fi-korten visar total, matchad och omatchad aktivitet samt kända enhetsnamn direkt.
- Soluppgång, solnedgång och ungefärlig månfas i telefonens väderkort och HA:s Hemmet.
- Tryck på vädret på klockan för sol- och måndetaljer. Huvudvy och always-on oförändrade.

## 1.0.101

- HA och telefon: separat Wi-Fi-aktivitet för Huvudbyggnaden och Lillstugan, med observationer senaste fem minuterna och expanderbara matchningar till namngivna anslutna enheter.
- Exakt MAC-matchning; omatchade sökningar är inte bevis för oanslutna enheter eller personer. Anslutningsantal och besökarnas Hemma/Borta påverkas inte.
- Insamling via passiv hostapd-prenumeration på Jämjös fyra puckar, utan ändrat radioläge eller kanal. Installationen av pucktjänsten görs separat från tillägget.
- Gemensam release 101; klockans funktioner är oförändrade. Ingen HA Core-omstart krävs.

## 1.0.100

- Rättar startfelet i 99: installerar konkreta openssh-client-default och openssh-keygen.
- Båda färdiga containerbilderna måste klara ett prov med SSH-nyckelgenerering, publikt nyckeluttag, startskriptets syntax och Python-importer innan den gemensamma versionen publiceras.
- Innehåller nyhetsförbättringarna från 99. Telefonens och klockans funktioner är oförändrade från 99.

## 1.0.99

- Nyheter: högst två poster per följt ämne i vanliga flödet, normal poänggräns även för Drake och separat lista under Följda ämnen.
- Guardian Culture, Variety och Guardian Internet kompletterar källorna med kultur och internetfenomen. Samma begränsade AI-batchstorlekar och högst fyra samtidiga källhämtningar.
- Kreditfel avbryter återstående AI-batcher; sparade nyheter behåller tiden och får det nya urvalet även vid fel.
- Telefon: en kort statusrad med tryckbara detaljer ersätter stora felblock. Samma förkortning används i Systemkontroll.
- Gemensam release 99. Klockans funktioner och HA Core-filer är oförändrade.

## 1.0.98

- Telefon: snabbare återanslutning till HA med verifierade adresser, nätberoende vägval, gemensam anslutningskontroll och 15 sekunders paus efter fel.
- Samtidiga hämtningar av HA:s tillstånd delar pågående anrop. Osäker leverans av vanliga servicekommandon skickas inte automatiskt igen via en annan adress.
- Telefon: kompakt målservicevarning, tydlig Dexcom-lästid, nyhetscache, bättre tomma flöden samt Wi-Fi-sökning och tryckavläsning.
- HA Core-integrationen dagskoll_wifi 1.2.0 och Wi-Fi-kortet stöder valfria personkopplingar till flera enheter. Core-filerna installeras separat.
- Gemensamt versionsnummer 98; inga nya klockfunktioner eller ändringar i tilläggets körkod i denna release.

# Ändringslogg

## 1.0.97

- Högst två schemalagda tunga jobb kör samtidigt, med utspridd uppstart. Målservice, status och väder får egna körmöjligheter.
- Långvariga körningar och ihållande minnestryck ger driftvarningar. Fel i intervallberäkning får kontrollerat återförsök och tillfälliga schemaläggningsfel avslutar inte schemaläggaren.
- Köstatus visas på svenska i telefon och HA. HA:s uppdragsvy får infällbara minnesvärden.

## 1.0.96

- Telefonen får ett testläge under Nattens ljud: kontroll av notisåtkomst, ljudstyrning och Buds Live, direkt pausprov och separat historik för automatisk sömnsignal och bekräftad paus.
- Gemensam release 96 för HA, telefon och klocka. Ingen ändring av klockans funktion eller HA:s insamling.

## 1.0.95

- HA, telefon och klocka använder samma sista versionsnummer. Den här releasen är Dagskoll 95: HA 1.0.95, telefon 1.1.10.95 och klocka 1.0.19.95.
- Installationsvyerna visar om alla tre komponenterna är synkade eller om en uppdatering återstår.

## 1.0.94

- Enheter på Nygatan, i Huvudbyggnaden och i Lillstugan kan namnges och väljas till respektive besökarlista direkt i Home Assistant. Närvaron har fem minuters frånvarobekräftelse och visar hemkomst eller senast hemma; avbruten insamling visas som okänd.
- Telefonens tre platser visar samma besökarlistor från Home Assistant. Den äldre separata Nygatan-listan används bara under övergången tills den nya datamodellen är aktiv.
- HockeyAllsvenskans borttagna JSON-flöde ersätts med Svenska Ishockeyförbundets officiella spelschema och live-sida för säsongen 2026/27. HTML-felsvar kan inte längre läcka ut som JSON-felet `Expecting value`.

## 1.0.93

- Wi-Fi-inventering per byggnad till Dagskolls HA-integration: namn, antal och historik för Huvudbyggnaden och Lillstugan. Ofullständig eller avbruten insamling rapporteras som otillgänglig.

## 1.0.92

- Underkända AI-citat ersätts direkt med nya försök. Förslagen som avvisats skickas med som sådant att undvika, och samma text granskas inte flera gånger.
- Högst tolv kandidater per körning; inga fler påbörjas efter fyra minuter. Vid uttömda försök eller tekniska hämtnings-/granskningsfel behålls föregående godkända citat och schemat försöker senare.

## 1.0.91

- Citat följer svenskt dygnsskifte och gör nytt försök efter fel. Misslyckat byte behåller citat, datum och omdöme. Omdömen måste ange citatets id, även vid flera citat samma dag.
- Nytt citat kvitteras först när försöket är klart. HA och telefon visar fel i stället för falsk framgång. Telefonen behåller senast hämtade citat vid anslutningsfel.
- Arkivvakten jämför alla hämtade träffar före visningens gräns på tolv. Nya fynd prioriteras och ofullständiga sökningar märks.
- Målservice tar bort felaktiga händelser före matchstart. HTTP 429 pausar bara den begränsade källan, respekterar Retry-After och fortsätter reservkällorna. Pausen överlever omstart.
- Installationskontrollen verifierar även citatkortet och undviker gamla terminalutdata vid filkontroll.

## 1.0.90

- Dagens råd är nu **Dagens citat**: ett verkligt citat av en verklig person, med upphovsperson och källa. Kortet visar citatet och vem som sagt det; långtryck ger källan, en förklaring av vem personen var och i vilket sammanhang orden fälldes, samt tummarna och knappen Nytt citat.
- Attributionen är det svåra, inte citatet. En språkmodell hänger gärna ett känt namn på en trovärdig rad, och de mest citatvänliga raderna är just de som oftast tillskrivs fel person. Därför måste valet ange verk och årtal, granskningen bedömer enbart om citatet är äkta och rätt tillskrivet, och **osäkerhet betyder nej**. Det är omvänt mot råden, där en osäker granskare skulle godkänna.
- Koden avvisar det granskningen inte ska behöva argumentera om: saknad eller namnlös upphovsperson, och källor som "okänd", "tillskrivs", "ett tal" eller bara ett årtal. En källa som ingen kan kontrollera är ingen källa.
- Källan visas för läsaren, så att citatet går att kontrollera.
- Ett råd som ligger kvar i cachen från 1.0.89 saknar upphovsperson och är därmed inget citat. Det byts ut vid nästa körning i stället för att visas utan hänvisning.
- Sensorn heter fortfarande `sensor.dagskoll_advice` men visas som "Dagens citat". Entitets-id:t är oförändrat så att historiken följer med.

## 1.0.89

- Ett råd som inte går att förklara publiceras inte längre. Förklaringen skrivs innan rådet godkänns, och misslyckas den skrivs ett nytt råd i stället. Slår det fel alla tre försöken behålls gårdagens råd, precis som när granskningen underkänner. Ägaren vill hellre ha gårdagens råd än ett oförklarat.
- Råd som skrevs före 1.0.88 saknade förklaring och visade "ingen förklaring kunde skrivas". De får nu sin förklaring ifylld vid nästa körning i stället för att stå tomma.
- Nytt: be om ett nytt råd från telefonen. Knappen "Nytt råd" i förklaringsrutan skriver om dagens råd direkt. Det gamla rådet läggs i historiken så att det nya blir ett annat, och pausen efter ett misslyckat dygn hindrar inte en knapptryckning.

## 1.0.88

- Håll inne dagens råd i telefonen så förklaras det i en ruta, och där går det att ge tummen upp eller ner. Förklaringen skrivs av AI när rådet godkänts och ligger färdig i sensorns attribut, så rutan öppnas direkt utan att vänta på ett anrop. Misslyckas förklaringen publiceras rådet ändå.
- Tummarna sparas och visas för den som skriver nästa råd, som två korta listor över vad som fallit i smaken och inte. Det är prompten som styrs, ingen modell som tränas om. Tolv exempel av varje sort sparas, och de överlever dygnsbytet.
- Ny MQTT-åtgärd `feedback` på `jamjo/advice/command`. Dagen måste följa med, så att en tumme på ett kort telefonen inte hunnit uppdatera inte kan landa på fel råd.

## 1.0.87

- Dagens råd fastnade. Granskningen underkände varje förslag på grunder den hittade på: den påstod att längden "kan överskrida 180 tecken" trots att koden redan kortat texten. Kortet stod stilla på rådet från 11 september i två dygn. Nu avgörs längd, utropstecken, emoji och inledande hälsningsfras i kod, och granskaren får bara det som verkligen kräver omdöme. Granskningen använder dessutom den större modellen; att låta den minsta modellen bedöma sin egen text mot en kravlista fungerade inte.
- Ett för långt råd kortas inte längre mitt i en mening utan skrivs om. Tre försök i stället för två, eftersom ett förslag som faller på en maskinell kontroll inte kostar något granskningsanrop.
- Lokalhistoriken för Jämjö är uppdaterad med koordinatsökningen i Lantmäteriets arkiv: 25 kartakter i stället för nio, kartorna från 1735 och 1772, och svaret på var huset står. Det är inte någon av byns fem gårdar utan ett hus i byns södra ände, utsatt som 11:1 på 1978 års ekonomiska karta och synligt redan på flygbilden från 1938, med dammen femtio meter norrut.
- Ny sensor **Lokalhistorisk vakt**. Den veckovisa arkivsökningen kommer ihåg vad den sett förut och räknar upp vad som är nytt. Nya spår märks också i Upptäck-kortet. Första körningen utropar ingenting; poängen är att fånga en förändring, inte att läsa upp utgångsläget.

## 1.0.86

- Reddit-hämtningen identifierar sig nu i det format Reddit kräver, `plattform:app-id:version (by /u/användarnamn)`, i stället för en generisk sträng. Reddit stryper okända klienter hårdast, och de tre flödena har svarat 429 sedan 8 september. Den befintliga pausen rörs inte: den löper ut av sig själv och nästa försök görs då med den nya identiteten.

## 1.0.85

- Dagens råd: ett kort och torrt råd per dygn, skrivet av AI och granskat av ett andra anrop innan det publiceras. Underkänt förslag ger ett nytt försök; misslyckas dygnet behålls gårdagens råd och kortet märks som äldre. Resultatet cachas per dygn, så kostnaden är två små anrop om dagen. Kräver att OpenAI är aktiverat; annars skapas varken sensor eller jobb.
- Lokalhistoriken för Jämjö och Nygatan är nu en sökning som körs om i stället för en fast lista. Riksarkivets records-API frågas med en sökplan per plats, fel Jämjö i Blekinge filtreras bort och högst tolv nya spår visas märkta som olästa arkivförteckningar. Kurerade fynd och en sammanfattande text visas även när källan är nere.
- Nytt kommando `jamjoctl local-history` kör om arkivsökningen för hand och skriver ut vad den skulle publicera. Med `--refresh` töms även veckocachen.

## 1.0.84

- Lokalhistoria för Jämjö i Gärdslösa på Öland och Nygatan i Kalmar med källänkar och tydlig skillnad mellan hus och närområde.
- Nya cachade läsare för pollen/UV/luftkvalitet, MusicBrainz och valbara Ticketmaster-, NASA-, Guardian- och TheSportsDB-källor. Nycklar anges i tilläggets konfiguration.
- Lokal GEDCOM-import med beständig originalfil, familjerelationer, livshändelser och kontroll av saknade uppgifter. Nya telefonvyer läser på begäran och ger inga nya klockanrop.

- DNA-status väntar på MQTT-kvitto och återhämtas efter avbrott utan att äldre status skriver över den färdiga granskningen.
- Glooko hämtar om nyligen avslutade och ofullständiga dagar med begränsad frekvens, så att sena uppladdningar kommer med i historiken.
- SVT får korrigera ett uttryckligt slutresultat från samma källa utan att matchen återöppnas.
- Sena vädersvar efter ett platsbyte får inte återställa prognosen för den gamla platsen.
- Fondvärdering visar okänt totalvärde när kurser saknas. Fondkommandon i den separat installerade Core-integrationen 1.0.4 sparar registrering och kvitto tillsammans och bekräftar före kursuppdateringen.
- Installationsmanifestet uppdateras och får en automatisk kontroll mot källfiler, dashboards och tilläggsversion.

## 1.0.83

- SVT:s slutresultat utan avsparkstid kan bekräfta en redan bevakad match, även när sidans datum byts efter midnatt. Okända, tvetydiga och framtida matcher avslutas inte av en sådan rad.
- Bekräftat slut prioriteras framför en äldre liverad och sparas över omstart. Halvlek uppskattas bara för påbörjade matcher på rätt dag.
- Nyheter får tolv fler källor: CNN, Fox News, Al Jazeera, Meduza, The Moscow Times, TASS, The Kyiv Independent, Ukrainska Pravda, CNA, South China Morning Post, DW och ABC Australia. CNN använder sitt aktuella officiella nyhetsindex; äldre RSS används inte.
- TASS märks som rysk statlig källa med risk för propaganda. AI-bedömd möjlig propaganda från alla länder visas med konkret skäl och källstatus. Relevant material döljs inte enbart på grund av denna märkning.
- Nyhetsbedömningen tar högst 24 kandidater per omgång med turordning mellan källor. Skvaller och nättrender behåller separata omgångar. Reddits gemensamma paus och återförsök behålls; utvecklarkonto räcker inte för godkänd API-åtkomst.

## 1.0.82

- Reddit-flöden hämtas i följd. Ett HTTP 429-svar pausar samtliga Reddit-flöden, även dem som senast fungerade, medan övriga källor fortsätter parallellt.
- Gemensam väntetid sparas över omstart och manuell uppdatering. Den börjar på 15 minuter, ökar vid upprepade stopp och respekterar längre Retry-After. Befintliga väntetider från 1.0.81 tas med.
- Det Reddit-flöde som väntat längst får nästa försök först. Skippade anrop räknas inte som nya misslyckade hämtningar. Tidigare innehåll och dess publiceringstid bevaras inom befintliga cachegränser.
- Källstatus förklarar pausen på svenska. Reddits åtkomstbegränsning kan fortfarande kvarstå; uppdateringen inför ingen OAuth-inloggning.

## 1.0.81

- Målservicekällor hämtas parallellt. Färdiga resultat publiceras direkt, källor som dröjer får en tidsgräns och sena svar kan inte skriva över nästa insamling. Matchbevakningens intervall räknas från körningens start.
- Nyhetskällor får sparad väntetid vid fel, inklusive Retry-After, och behåller giltigt äldre underlag. Delvis uppdaterade flöden visar källfel och senaste lyckade hämtning.
- DNA-granskningen behåller en tidigare förklaring med dess källor och datum när ny AI-text saknas eller är ofullständig.
- Radioreläet försöker återansluta två gånger vid korta källavbrott och stänger lyssnarna om återhämtningen misslyckas. Gammal förbuffert rensas.
- Uppdragshistoriken skiljs från automatisk steg-/versionsrapportering. Request-ID:n har separat lagring med tids- och storleksgränser.
- Fondregistrets skrivfel återställer minnestillståndet. Aktiv fondhantering kräver även uppdatering av Core-integrationen till 1.0.3.

Rättningarna från granskningen omfattar också separata telefon- och klockuppdateringar. Verifiering och dåvarande installationsstatus finns i Git vid `6d2aebd` i rättningsrapporten från 8 september 2026.

## 1.0.80

- Nytt visningsnamn: Dagskoll. Ljus turkos husikon med vit symbol och gul punkt, gemensam med telefon och klocka.
- Befintligt tilläggs-id, MQTT-ämnen och sparade inställningar behålls.

## 1.0.79

- Allsvenskans egen matchkälla ger fotbollsresultat, uttryckliga slutbesked och kommande avsparkar. SVT Text finns kvar som reserv. Samma match slås ihop även med namnformen Djurgårdens IF.
- Kontroll var femte minut utan match och var 20:e sekund från tio minuter före känd avspark. SVT-sidor hämtas med högst fyra samtidiga anrop.
- En pågående bevakning kan avslutas manuellt från telefonens Matcher. Detta sparas över omstarter, men märks inte som ett bekräftat slutresultat. Ett senare officiellt slutbesked kan bekräfta resultatet.

## 1.0.78

- Att följa en artist eller begära ombedömning tömmer inte längre hela det sparade nyhetsurvalet. Bara kandidater som faktiskt har ombedömts ersätts; ännu obehandlade poster och poster i misslyckade batcher ligger kvar inom ordinarie åldersgräns.
- Prioriterat skvaller får en separat bedömning med högst tre kandidater utöver de åtta vanliga skvallerplatserna. Drake lyfts överst utan att ta övriga skvallrets bedömningsplatser.
- En ombedömd post som inte längre väljs tas bort. Ändrade intressen/uteslutningar och ändrad bedömningsversion fortsätter att rensa inkompatibelt underlag.

## 1.0.77

- Drake-bevakningen kräver en konkret aktuell händelse eller ett konkret rykte. En tom fyndrapport som ”inget nytt hittat” får inte bli en prioriterad skvallerpost.
- Bevakningsposten får en klickbar verifierad källänk även när modellen lämnar önskad länk tom. Rättningen upptäcktes vid driftskontrollen av 1.0.76.

## 1.0.76

- Reddit r/OutOfTheLoop och Flashbacks aktuella trådar om uttryck, memes och nätfenomen används även för Trender på nätet. Trendbedömningen söker kompletterande webbkällor och kräver en begriplig förklaring och ett identifierbart fenomen. Vanliga forumfrågor blir inte nättrender bara för att de är populära.
- Följda skvallerämnen lyfts först och omfattas inte av den vanliga relevansgränsen; material utan källstöd eller med avvisad bedömning återinförs inte. Drake avser rapparen, med avgränsning mot namnlika personer.
- När Drake följs hämtas r/Drizzys nya inlägg och en separat webbevakning körs högst var sjätte timme. Sökningen fungerar även när ett direkt forumflöde inte kan läsas. Rykten märks fortfarande Obekräftat.
- Flashbacks lista hämtas en gång per körning för båda kategorierna. Ingen uppdatering av telefon eller klocka behövs.

## 1.0.75

- Reddit är en egen skvallerkälla via r/popculturechats offentliga Hot-flöde, utöver kompletterande Reddit-sökning. Gamla fastnålade poster, odaterat material och framtidsdateringar filtreras bort.
- Forumuppgifter från Reddit får samma märkning och möjlighet till ombedömning som Flashback. RSS-flödets publiceringstid prioriteras framför tiden då posten uppdaterades.

## 1.0.74

- Källlänkar tas även från sökverktygets direkta sidöppningar och sökning på en sida. Dessa åtgärder saknar ibland sökresultatlistan; tidigare kunde en genomförd forumläsning därför felaktigt bedömas som ett svar utan källor.

## 1.0.73

- Skvallerrubrikens märkning följer källstatusen: Obekräftat för rykten, Blandade uppgifter för blandat underlag och ingen ryktesetikett för rapporterade uppgifter. Rättar en motsägande AI-rubrik som upptäcktes vid driftskontrollen av 1.0.72.
- Aktuella poster bedöms om så att den tydligare märkningen används direkt.

## 1.0.72

- Skvallerbedömningen söker öppna kompletterande källor, inklusive Flashback och Reddit, när tidningsunderlaget är tunt eller låst. Källknappen kan leda direkt till en verifierad alternativ länk.
- Flashbacks aktuella kändis- och kreatörstrådar kan själva ge skvallerposter. Aktuell uppmärksamhet skiljs från trådens historiska antal svar, och aktiva trådar kan bedömas på nytt efter sex timmar.
- Intressanta obekräftade forumuppgifter tillåts utan mediebekräftelse och märks tydligt som Obekräftat. Forumaktivitet höjer inte uppgifternas sanningsstatus.
- Källfel isoleras och befintlig hantering av nyheter, trender och pushaviseringar behålls. Ingen telefon- eller klockuppdatering behövs.

## 1.0.71

- Målservice upptäcker matcher via CEV och HockeyAllsvenskan även när de inte finns i SVT Text; regelbunden fullsökning fortsätter under pågående bevakning.
- Källfel får snabbare återförsök och skiljs från ett verifierat tomt matchschema. Sparade resultat behåller tiden för senaste källkontroll.
- Bekräftade slutresultat och resultatkorrigeringar sparas, och hockeyns förlängningsperioder kan visas. Matchidentitet och händelser bevaras över omstart.

## 1.0.70

- Snabbare hämtning av senaste nätverksmätning och index för historikrensing.
- Nyhetskällor hämtas upp till fyra samtidigt med bibehållen källordning och felredovisning.
- Ordnad nyhetscache behåller nyligen bedömda poster vid stor historik och undviker onödiga AI-anrop.
- MQTT återställer online-status vid återanslutning efter ett avbrott.
- Befintliga funktioner, uppdateringsintervall och lagringstider behålls.

## 1.0.69

- Kortare DNA-förklaringar på vardagssvenska med betydelse och osäkerhet per träff.
- Hälsospår förklarar ämnet utan att en mätt markör framställs som personlig risk.
- AI sammanfattar forskningen i två korta meningar och en separat osäkerhet.
- Rättade forskningsrubriker för ljusutlöst nysning och åksjuka.

## 1.0.68

- Statusentiteten blir otillgänglig när tillägget stannar eller dess puls uteblir.
- Telefonen markerar gammal uppdragsstatus och visar även avslutade kommandon i detaljerna.

## 1.0.67

- Oberoende jobb: nyhets-AI, Glooko och övriga källor blockerar inte nätverk eller målservice.
- Beständig uppdrags- och händelsehistorik, verkliga kommandokvitton och AI-tokenmätning.
- Nyheter: ombedömning, återanvändbara bedömningar, sparade uttryck och följda ämnen.
- Glooko: läser pumpsynktiden även ur JavaScript-objekt och samlar avslutade dygn centralt.
- DNA: 25 forskningsmarkörer, blandat litteratururval, katalogtäckning och källförändringar.
- Samlad installationskontroll och versionstelemetri. Ingen ny stugvy.

## 1.0.66

- Tre separata flöden: Nyheter, Skvaller och Trender på nätet.
- Nättrender hämtar meme- och uttrycksförklaringar från Know Your Meme, med
  Google Trends som kompletterande signal. Vanliga söktoppar filtreras bort.
- Betydelse, ursprung, illustrativa exempel, aktualitet, osäkerheter och källänk.
- Skvaller från Nöjesbladet och BBC Entertainment med tydlig källstatus.
- Egen skvallerknapp i HA, balanserad historik och återförsök vid delfel.
- Den gamla standarduteslutningen av kändisskvaller migreras en gång.

## 1.0.65

- Separata modellval för nätverk, nyheter och DNA. Nätverket behåller sitt
  tidigare val; nyheter och DNA-förklaringar använder GPT-5.4 mini som standard.
- Manuell DNA-granskning från telefonen och HA med status, historik och
  skydd mot dubbla körningar. Tidigare rapport behålls vid fel.
- Tio nya forskningsspår med uttryckligt obekräftad personlig tolkning.
- Hämtar offentliga studier via Europe PMC. AI förklarar hela det fasta
  forskningsurvalet utan att få personliga genotyper eller hälsovärden.
- Ny import kontrollerar build 37, saknade mätningar och motstridiga dubletter.


## 1.0.64

- Tar emot en lokalt skapad DNA-tolkning med ett strikt urval vardagliga
  egenskaper och forskningslänkar.
- Sparar endast använda markörer och tolkningar i appens privata data; den
  fullständiga DNA-råfilen lämnar inte datorn.
- Publicerar rapporten som `sensor.delin_hub_dna_egenskaper` för HA och
  Delin Hub-telefonen.

## 1.0.63

- Tar emot en lokalt skapad och strikt validerad 1177-import med HbA1c, LDL,
  eGFR och albumin/kreatinin utan att journalens fritext skickas till Home Assistant.
- Sparar journalhistoriken i appens beständiga data och publicerar den som en
  enda MQTT-sensor för Delin Hub-telefonen.
- Undantar sammanfattningssensorn från Home Assistants recorder-historik.

## 1.0.49

- Slår sparsamt upp telefonens avrundade position till ett ortnamn via
  OpenStreetMap och behåller resultatet i tilläggets lokala cache.
- Skickar ortnamnet med telefonens centrala väderprognos till Delin Hub-appen.

## 1.0.48

- Förnyar en utgången Glooko-session direkt med de sparade uppgifterna och
  gör om hämtningen utan att invänta nästa schemalagda körning.

## 1.0.47

- Hämtar väder från Open-Meteo var femtonde minut för Stugan och Nygatan.
- Tar emot en avrundad position från Tobias telefon och publicerar dess aktuella
  väder som en egen Home Assistant-sensor.
- Behåller senaste giltiga prognos vid tillfälliga källfel och märker den som
  gammal i stället för att tömma dashboarden.

## 1.0.46

- Märker varje börsvärde som `Pågående, fördröjd`, `Senaste stängning` eller
  `Senast sparad` och publicerar kurstiden i börsens lokala tid.
- Förtydligar på Börser-sidan att värdena inte ska tolkas som realtidskurser.

## 1.0.45

- Följer OMX Stockholm Benchmark GI och Cap GI som närmaste marknadsreferenser
  för den förvalda fonden, samt OMXS30.
- Lägger till S&P 500, Nasdaq Composite, Dow Jones, Euro Stoxx 50, DAX,
  FTSE 100, Nikkei 225 och Hang Seng.
- Publicerar kurs, dagsändring i procent och punkter samt källans kurstid till
  Home Assistant var tionde minut. Senaste giltiga värde behålls vid tillfälliga
  källfel och markeras då som gammalt.

## 1.0.44

- Byter appnamnet i Home Assistant från Jämjö nätverksövervakning till Delin Hub.
- Lägger till samma hus- och pulsikon som telefonappen i Home Assistants appvy.

## 1.0.43

- Hindrar setresultat från avslutade volleybollmatcher utan starttid från att kopplas till föregående fotbollsmatch.
- Visar första eller andra halvlek för fotboll, handboll och bandy utifrån avsparkstiden när SVT Text saknar halvleksdata, utan att visa en påhittad matchminut.

## 1.0.42

- Ersätter de hårdkodade valen Kalmar FF och Kalmar HC med generella lagsökord.
- Följer som standard alla SVT Text-lag vars namn innehåller `Kalmar`, i samtliga sporter.
- Lägger till ett HA-fält där flera egna sökord kan anges med komma eller semikolon.
- Behåller Sverige som ett separat lagval med sportfilter och migrerar äldre Kalmar-inställningar automatiskt.

## 1.0.41

- Låter endast matcher som finns i SVT Texts målservice aktivera målservicen.
- CEV och HockeyAllsvenskan används enbart för att komplettera en SVT-match med tätare ställning, matchtid och händelser.

## 1.0.40

- Visar poängställningen i aktuellt set på volleybollens poänghändelser i stället för matchens setställning.

## 1.0.39

- Lägger till matchhändelser för samtliga sporter och publicerar dem som en del av den aktiva matchen.
- Använder HockeyAllsvenskans Game Center för periodtid, mål, utvisningar och timeout i Kalmar HC-matcher.
- Bygger ut testmatchen med händelsetyp, lag, spelare, matchtid och detaljtext.

## 1.0.38

- Visar halvlek och delresultat för fotboll, handboll och bandy när SVT Text levererar uppgifterna.
- Visar period och periodresultat för ishockey och innebandy samt set och poäng för volleyboll.
- Bygger ut testmatchen i Home Assistant med delnummer, delställning och knappar för nästa del.

## 1.0.37

- Roterar en tidigare inkonsekvent SSH-nyckel en gång vid migrering till GitHub-appen.

## 1.0.36

- Återskapar automatiskt ett trasigt eller inkonsekvent SSH-nyckelpar.

## 1.0.35

- Loggar SSH-klientens autentiseringsdiagnostik vid anslutningsfel.

## 1.0.34

- Synkroniserar SSH-publiknyckeln från den privata nyckeln vid varje appstart.

## 1.0.33

- Förbättrar SSH-diagnostiken vid anslutningsfel.

## 1.0.32

- Begränsar SSH till appens avsedda nyckel och publiknyckelautentisering.

## 1.0.31

- Loggar även den publika nyckel som faktiskt härleds från privatnyckeln.

## 1.0.30

- Loggar den publika OpenWrt-nyckeln vid varje appstart för enklare SSH-felsökning.

## 1.0.29

- Lägger till tydliga sensorer för senaste fondtransaktion, köp och försäljningar.
- Visar väntande transaktioner och de tio senaste händelserna som attribut i Home Assistant.

## 1.0.28

Avslutar svensk volleybollmålservice direkt när CEV markerar matchen som slut.
En gammal mellanställning som ligger kvar på SVT Text kan därmed inte hålla
matchen aktiv på telefonen och klockan.

## 1.0.27

Hämtar Glookos 14-dagars GMI i både procent och IFCC-enheten mmol/mol samt
genomsnittligt total-, basal- och bolusinsulin per dag. Värdena publiceras som
egna Home Assistant-sensorer och som attribut på Glooko-statusen för
telefonappen. GMI märks som ett uppskattat HbA1c och inte som ett laboratorieprov.

Svenska landskamper i volleyboll använder CEV:s officiella livekälla för
setställning och pågående setpoäng. SVT Text ligger kvar som reserv och för de
övriga sporterna.

## 1.0.26

Uppdaterar SVT Text var 20:e sekund under en aktiv målservicematch i stället
för en gång per minut. Det gör att poängen i pågående volleybollset når mobil
och klocka med betydligt mindre fördröjning. Intervallen för kommande matcher
och dagar utan bevakade matcher är oförändrade.

## 1.0.25

Låter Home Assistant-komponenten `jamjo_funds` ensam äga fondportföljen. Den
äldre fondmotorn i nätverkstillägget startas inte längre. Det gamla
`fund_portfolio_enabled`-fältet finns kvar enbart för kompatibilitet med sparade
inställningar. Därmed kan två separata transaktionsfiler inte längre publicera
mot samma sensorer och kommandon.

## 1.0.24

Lägger till en avstängd Glooko-insamlare för Omnipod 5. När den aktiveras i
tilläggets lokala inställningar publiceras synkstatus, senaste pumpdata och
dagens sammanräknade insulin, basal och bolus som MQTT-sensorer. Inloggningsfel
eller ändringar i Glookos webbgränssnitt kan inte stoppa nätverksövervakningen,
och kontouppgifterna publiceras aldrig till MQTT eller Git.

## 1.0.23

Publicerar kommande matcher från dagens SVT Text-målservice i
`upcoming_matches`. Listan använder samma lag- och sportfilter som den aktiva
målservicen, men innehåller bara matcher som fortfarande visas som `X-X`.

## 1.0.22

Anger separata MQTT-statusvärden (`ON` och `OFF`) för målservicens växlar.
Växlarna kan fortfarande skicka sina JSON-kommandon men visas nu med korrekt
läge i Home Assistant i stället för `unknown`.

## 1.0.21

Läser MQTT-adress och port direkt från Supervisor-miljön. Tidigare ändrade
startskriptet alla TOML-rader som hette `host` eller `port`; utan den gamla
inventeringsfilen kunde det även skriva MQTT-värdnamnet som adress på puckarna.
Puckarnas adresser lämnas nu alltid orörda.

## 1.0.20

Utökar SVT Text-målservicen till en gemensam livekanal för mobil och klocka.
Sverige kan följas per sport, Kalmar FF följs alltid som fotboll och Kalmar HC
som ishockey. Home Assistant får reglage för lag, sport och klockprioritet samt
ett 30-minuters testläge med valbart lag, sport, hemma/borta och resultat.
Testläget påverkar inte de äldre Kalmar-entiteterna och kan därför inte utlösa
befintliga riktiga målnotiser.

Versionen levereras som en förbyggd ARM64/AMD64-image från GHCR. Home Assistant
behöver därför inte längre bygga tillägget lokalt. Den gamla gemensamma
bootstrap-nyckeln är borttagen ur byggkontexten; varje installation använder
endast sin unika SSH-nyckel i den beständiga `/data`-volymen.

## 1.0.19

Rapporterar alla fondbelopp med ISO-valutan `SEK` i stället för visningsnamnet
`kr`. Det matchar Home Assistants statistikmetadata och tar bort lagningarna om
ändrade enheter utan att ändra beloppen eller historiken.

## 1.0.18

Tar bort den gamla Cloudflare Quick Tunnel-URL-vakten. Home Assistant använder nu
fast adress via `ha.jamjo.uk`, så addonen läser inte längre Puck 1-loggen och
skickar inte SMS, push eller e-post när den tidigare slumpade URL:en ändrades.

## 1.0.15

URL-byte skickas nu även till SMTP-målet `notify.jamjo_tobias`.

## 1.0.14

Lägger till övervakning av Cloudflare Quick Tunnel-adressen på Puck 1. När
adressen byts skickas en pushnotis till mobilen och ett SMS via ZTE-bryggan.
Den första adressen registreras utan att skicka larm.

## 1.0.13

Radion tystnade. Inte alltid, men ofta: tryck på P1, ett ögonblicks ljud, och
sedan sju till tjugotvå sekunders tystnad innan den kom igång. En hel eftermiddags
mätande gav den här listan över vad det **inte** var:

| Prövat | Resultat |
|---|---|
| Högtalarens wifi | lokal fil spelar på 0,28 s, felfritt i 30 s |
| Förbindelsen ut | 0 % paketförlust över 40 pingar |
| DNS och AdGuard | 0,05 s kallt, 0,00 s cachat |
| Chromecastens uppstart | 2,4 s efter tjugo minuters tystnad |
| IPv6 utan väg ut | avstängt på alla fyra puckar, ingen skillnad |
| Mesh-nätet | högtalaren sitter direkt på puck 1 |
| Home Assistant | tjänsten svarar på 0,5 s |

Det som återstod: **Sveriges Radios ström, och bara den.** Samma högtalare
spelar SomaFM utan ett enda avbrott i 26 sekunder. Två olika högtalare av två
generationer stannar båda på SR. Ingen av dem stannar på något annat.

Varken bandbredd eller förskott förklarar det – båda servrarna levererar
ungefär två och en halv gånger realtid (SR 230 kB på 8 s, SomaFM 372 kB).
Vad SR:s server gör som mottagarna inte tycker om vet jag fortfarande inte, och
jag kan inte ta reda på det: de blockerar CORS, så ingen webbläsare i huset får
läsa deras svar.

- **Ny modul `radiorelay.py`.** Tillägget håller strömmen mot Sveriges Radio,
  sparar de senaste åtta sekunderna i minnet, och serverar den vidare på
  `http://192.168.1.249:8099/radio/p1`. Högtalaren får hela försprånget på en
  gång i lokalnätets hastighet – samma väg som den lokala testtonen, som spelar
  på tre tiondelar.
- Kanalerna är `p1`, `p2`, `p3` och `p4kalmar`, med adresser hämtade ur
  Sveriges Radios eget API. Inga gissade adresser: `http-live.sr.se`, som jag
  först misstänkte, existerar inte.
- **Strömmen stängs efter tre minuters tystnad.** Förbindelsen är mobil och
  troligen betald per gigabyte; att hålla den öppen dygnet runt vore att lösa
  en irritation med en månadskostnad.
- En lyssnare som halkar mer än 512 kB efter kopplas bort i stället för att få
  äta minne. Pi:n har 900 MB och har hängt sig fyra gånger på ett dygn.
- Nya inställningar `radio_relay_enabled` och `radio_relay_port`, och porten
  8099 öppnas i tilläggets `ports`.
- 9 tester. Attrappströmmen levererar med paus, inte oändligt snabbt – utan det
  slog efterslämningsskyddet till och testet mätte fel sak.

## 1.0.12

Bakgrunden: Tobias stod i köket, telefonen satt på puck 1 med **-34 dBm**, och
`binary_sensor.tobias_narvaro` låg ändå kvar på `off`. Google Nest-högtalaren
sa därför ingenting när han kom fram. Puck 1:s DHCP-lista gav svaret:

```
<MAC-adress>   192.168.1.134   <telefonens nätverksnamn>
```

Telefonen använder en slumpad MAC-adress (`e2` har biten för lokalt
administrerad adress satt), inte den `<MAC-adress>` som stod i
inställningarna. En hårdkodad adress kan alltså sluta stämma utan att något
går sönder och utan att något syns i loggen.

- **`tobias_phone_mac` tar nu flera adresser**, separerade med komma, semikolon
  eller mellanslag. Android slumpar en adress per SSID, och nätet har tre.
- **Ny inställning `tobias_phone_hostnames`.** Tillägget läser
  `/tmp/dhcp.leases` från puckarna och matchar på namnet routern känner
  apparaten som – `<telefonens nätverksnamn>`. Namnet överlever att adressen byts, vilket
  adressen per definition inte gör. Det här är den egentliga rättningen; flera
  MAC-adresser är bara bältet till hängslena.
- Namnlistan **delas mellan puckarna**. Bara den puck som är DHCP-server har
  filen, men den täcker hela nätet, så en klient på puck 3 får ändå sitt namn.
- **Ny sensor `sensor.natverket_anslutna_apparater`** med hela nätets
  klientlista: MAC, namn, puck, nätverk, signalstyrka, och en flagga för om
  adressen ser slumpad ut. Utan den gick det inte att skilja "apparaten är
  borta" från "apparaten har bytt adress" – det var precis den frågan som tog
  en halv förmiddag att svara på.
- `hostname` ligger **sist** i `ClientSample` med flit. Två ställen i `cli.py`
  bygger den med positionsargument, så ett fält i mitten hade tyst flyttat
  `network` till fel plats.
- 25 nya tester, varav två kör på de riktiga DHCP-raderna från puck 1 –
  inklusive raden där apparaten inte uppger något namn (`*`) och därför ska
  hoppas över, inte heta stjärna.

### Närvaro per person

Närvaron var hårdkodad till en person. Nu är den en lista.

- **Ny inställning `personer`** – namn, MAC-adresser och nätverksnamn per
  person. Varje person får tre entiteter: `binary_sensor.<namn>_narvaro`,
  `sensor.<namn>_signalstyrka` och `sensor.<namn>_ansluten_puck`.
- Rader utan namn, eller utan något att känna igen personen på, hoppas över.
  En person som matchar ingenting hade bara blivit en sensor som alltid står
  på av, och det är värre än ingen sensor alls.
- De gamla `tobias_*`-entiteterna finns kvar oförändrade. Dashboards som pekar
  på dem fortsätter fungera.
- 9 tester till.

## 1.0.11

- Rättar adressen i Coop-provet. `api-version=v2` är obligatoriskt – utan den
  svarar servern 404, vilket är exakt vad provet rapporterade. Provet visade
  därmed att Pi:n **når** Coops API; det var bara adressen som var ofullständig.
  Nästa start loggar vad API:et faktiskt svarar, och då går Coop att koppla in på
  riktigt.

## 1.0.10

- **Matsedeln syns nu som sju brickor, en per veckodag.** Den låg först i ett
  markdown-kort, men markdown-kort renderar tomt i den här Home
  Assistant-versionen – jag provade med statisk text och även den blev en tom
  remsa, så det är kortet som är trasigt och inte mallen. Brickor fungerar.
- Sju nya sensorer: `sensor.matsedel_mandag` till `sensor.matsedel_sondag`. Varje
  sensor plockar sin egen dag ur `days`-listan, så det spelar ingen roll vilka
  dagar som är valda. Tillståndet är rätten, och attributen visar erbjudandet den
  bygger på, priset, butiken och ingredienserna.
- Är dagen inte vald står det "Ej vald", och saknas rätt står det "Ingen rätt" –
  inget tomt fält att gissa om.

## 1.0.9

- **Veckans matsedel byggd på butikernas verkliga extrapriser.** De två knapparna
  `button.matsedel_generera_valda` och `button.matsedel_bygg_inkopslista` – de
  sista gula rutorna i gränssnittet – fungerar nu.
- Två kedjor är verifierade att svara **utan inloggning**:
  - **ICA**: erbjudandena ligger i sidans HTML, i `window.__INITIAL_DATA__` under
    `offers.weeklyOffers`. Butiksid 1003467 (Supermarket Borgholm) och 1004348
    (Maxi Kalmar).
  - **Willys**: `GET /axfood/rest/v1/search/campaigns/offline?q=<butik>&type=PERSONAL_GENERAL`.
    Butiksid 2285 (Kalmar Hansa City).
- **Coop är inte inkopplad.** Slutpunkten är identifierad men har inte gått att
  verifiera – webbläsaren blockerar den med CORS och utvecklingsmiljön når inte
  coop.se. I stället loggar tillägget vid start vad Coops API faktiskt svarar, så
  att den kan kopplas in när svaret är sett. Väljer man en Coop-butik säger
  sensorn `okand_butik` i stället för att visa något påhittat.
- **ICA:s `personalOffers` läses aldrig.** De är knutna till ett inloggat konto.
  Ett test vaktar det.
- Matsedeln paras ihop dag för dag: varje rätt bygger på en råvara som faktiskt är
  på extrapris den här veckan. Finns ingen sådan rätt kvar skrivs det ut i klartext
  i stället för att en rätt väljs på måfå och påstås vara ett fynd.
- **Recepten är en inbyggd lista** i `matsedel.py`, tjugo vardagsrätter. De hämtas
  inte någonstans ifrån och påstår sig inte göra det. Det är erbjudandena som är
  hämtade; kokboken följer med tillägget.
- Valet är deterministiskt utifrån veckonumret: samma vecka ger samma matsedel hur
  många gånger man än trycker.
- Två fällor i ordmatchningen, båda täckta av tester:
  - Svenska varunamn sitter ihop ("Laxfilé", "Kycklingfilé"), så råvaran måste få
    matcha början av ett ord. Kravet att träffen börjar vid en ordgräns hindrar
    ändå "Relaxdryck" från att bli fiskrätt.
  - ICA:s varugrupp används som filter, så "Laxermedel" under Hälsa & skönhet
    aldrig kan bli middag.
- ICA:s butikssökning tar parametern `query`. Med `q` **svarar** tjänsten men
  filtrerar inte – den ger slumpmässiga butiker som ser ut som ett resultat.
  Uppslagningen filtrerar därför träffarna en gång till.
- "Bygg inköpslista" skriver varorna i `todo.inkopslista` via `todo.add_item`.
  Restdagar bidrar inte med några ingredienser, och listan innehåller inga
  dubbletter.
- Ny modul `ha_api.py` som läser användarens hjälpare (vald butik, valda dagar,
  resterflaggan). Den skriver **aldrig** tillstånd med `POST /api/states` – det
  var mönstret som gjorde att ett trettiotal entiteter försvann vid varje omstart.

## 1.0.8

- **Poddknapp för mobilen.** Ny `button.podd_skicka_till_mobilen` och
  `sensor.podd_mobil_spelare`. Trycker du på knappen publiceras det senaste
  avsnittets titel, program, längd och `audio_url`, och automationen
  "Podd: Spela i Mobilen Notis" – som väntat på exakt den sensorn utan att den
  funnits – skickar en notis med spellänk.
- Sensorn ligger på ett **eget** MQTT-ämne, `jamjo/podcasts/mobile/state`, och
  uppdateras bara när knappen trycks. Hade den speglat poddflödet hade varje nytt
  avsnitt gett två notiser, eftersom "SR Play: Snabbnotis" redan larmar om nya
  avsnitt.
- **Rättar en tyst bugg i kommandohanteringen.** `add_command_handler`
  prenumererade bara via `on_connect`. En hanterare som registrerades efter att
  anslutningen var uppe blev därför aldrig prenumererad, och knappen hade varit
  död utan att något syntes i loggen. Nu prenumereras ämnet direkt om klienten
  redan är ansluten.

## 1.0.7

- **Målnotiser för Kalmar FF och Kalmar HC.** Ny modul som läser SVT Texts
  målservice, sidorna 377–383. De uppdateras löpande under pågående matcher och
  har formatet `Sirius       - Häcken       X - X 19:00`, där `X - X` betyder att
  matchen inte startat. Hockeymatcher har dessutom en periodrad, `(1-1,1-2,0-0)`.
- Fyra nya entiteter: `sensor.kalmar_ff_live_match_score`,
  `sensor.kalmar_hc_live_match_score`, `sensor.kalmar_ff_pagaende_match` och
  `sensor.kalmar_hc_pagaende_match`. Ställningssensorn innehåller **bara
  siffrorna**, så dess tillstånd ändras när ett mål görs och inte när matchtexten
  ändras. Automationen `Kalmar FF: Mål-notifiering i realtid` letade redan efter
  exakt `sensor.kalmar_ff_live_match_score` men entiteten har aldrig funnits.
- Sporten avgörs av rubriken ovanför raden, aldrig av gissning, och lagnamn
  matchas som helt ord. Det är samma två regler som infördes i 1.0.4 efter att
  "Kalmar" matchat innebandyklubben "Kalmarsund".
- Pollningen anpassar sig: var 30:e minut när inget Kalmarlag står på
  målservicen, var 5:e minut när en match är inlagd men inte startat, och varje
  minut medan den pågår – och då bara den sida matchen står på, inte alla sju.
  Flyttar matchen till en annan sida läses allt om.
- Femton tester mot verkligt sidinnehåll. Två format som en första version
  missade fångades av en genomkörning mot alla sju sidorna: långa lagnamn får
  bara ett mellanslag före ställningen (`Preussen Mün - Karlsruher S X - X 18:00`),
  och fakta-/målskyttesidorna upprepar samma lagpar utan avsparkstid. Utan
  skyddet blev `Sirius` en "sport" och nästa match fick fel sportetikett.

## 1.0.6

- **Nu syns det vilken apparat som räknas som gäst.** 1.0.5 filtrerade rätt – bara
  klienter på gästnätet räknas – men publicerade bara antalet. Stod husets egen
  Chromecast på gäst-SSID:et räknades den, och det gick inte att se härifrån.
  Närvarosensorn har fått tre nya attribut: `lillstugan_guest_macs`,
  `lillstugan_clients` (MAC, nät, signalstyrka, aktiv) och
  `lillstugan_ignored_macs`.
- **Ny inställning `guest_ignore_macs`.** En kommaseparerad lista med MAC-adresser
  som aldrig räknas som gäster, oavsett vilket nät de sitter på. Tänkt för husets
  egna apparater som står kvar på gästnätet. Skiftläge spelar ingen roll.
- **Fondsensorerna har fått tillbaka `state_class: measurement`.** När den togs
  bort i en tidigare version klagade Core på "state_class removed" för tio
  entiteter, eftersom det fanns gammal långtidsstatistik utan matchande sensor,
  och nya grafer slutade byggas. Alla fondsensorer med enhet får nu statistik
  igen. (Ärendet `units_changed` för `fondportfolj_daily_change_sek` måste
  fortfarande kvitteras i Inställningar – det gäller enheten på historiken.)
- Nio tester för gästlogiken, bland annat att en Chromecast på gästnätet går att
  undanta utan att en riktig gäst faller bort, och att samma apparat på två band
  räknas en gång.

## 1.0.5

- **Ny bokningshämtning från Stugsommar.** Stugans bokningskalender läses från
  samma slutpunkt som sajtens egen kalender använder,
  `POST /pubweb/vishus12/calendar?houseid=<hus-id>&hotel=0&calendar=ÅÅÅÅMM`. Varje
  dag har en klass som säger om den är ledig (`_a`, `_b`, `_f`), upptagen (`_x`)
  eller utanför den bokningsbara perioden (`_n`), och `_z` markerar säsongens
  sista dag.
- Modulen skiljer **stängd säsong från bokning**. Efter säsongens slut är varje
  dag markerad som upptagen ända tills nästa års kalender publiceras – för hus
  <hus-id> gäller det allt efter 3 oktober 2026. De dagarna räknas inte som
  bokningar. Utan den skillnaden hade sensorn påstått en bokning på tretton
  månader.
- Fyra nya entiteter: `sensor.lillstugan_stugsommar_bokningar`,
  `sensor.lillstugan_nasta_bokning`, `sensor.lillstugan_sasongsslut` och
  `binary_sensor.lillstugan_uthyrd`. Svarar inte Stugsommar blir statusen `fel`
  och sensorn "Okänd" – aldrig ett påhittat datum.
- Den gamla `stugsommar.py` är borttagen, inte inkopplad. Den returnerade
  13–15 augusti 2026 som fast sträng oavsett vad sajten svarade.
- Gästnärvaron i Lillstugan räknade **alla** klienter som satt på Puck 2, även
  husets egna apparater. En Chromecast på det privata nätet rapporterades som
  gäst. Nu räknas bara klienter på gästnätet.
- Nya attribut på närvarosensorn: `lillstugan_clients_per_network` visar hur
  många klienter som sitter på varje nät, och `lillstugan_guest_network_detected`
  visar om OpenWrt kunde namnge näten. Går det inte att skilja näten åt behålls
  det gamla beteendet, men attributet avslöjar det i stället för att dölja det.
- Tobias telefon räknas fortfarande aldrig som gäst, och samma enhet på två band
  räknas som en.

## 1.0.4

- Rättar att Kalmar HC visade **innebandy** som hockey. Söksträngen "Kalmar"
  matchade klubben "Kalmarsund" på SVT Text sida 352, som är Innebandy SSL.
  Sensorerna visade en tabellplats och en kommande match från fel sport.
- En sida godkänns nu bara om dess rubrik nämner rätt sport.
- Lagnamn matchas som helt ord i stället för delsträng, så "Kalmar" aldrig
  matchar "Kalmarsund".
- Kalmar HC visar därmed "Okänd" fram till att hockeysäsongen startar och SVT
  publicerar en hockeytabell. Det är korrekt: säsongspremiären är i september.

## 1.0.3

- Ny sportbevakning byggd på SVT Text-TV via `api.texttv.nu`. Tabellplacering,
  nästa match och senaste resultat för Kalmar FF hämtas på riktigt från sida 343
  och 344. Hittas inte laget, eller svarar inte sidan, blir sensorn "Okänd" –
  aldrig ett påhittat värde.
- Kalmar HC söker igenom SVT:s hockeysidor och visar "Okänd" fram till
  säsongspremiären, i stället för en fryst tabell från förra säsongen.
- Ny soptömningsmodul som hämtar verkliga tömningsdatum från Borgholm Energi
  för den fastighet som anges i inställningarna. Visar nästa datum, vilka kärl
  det gäller och antal dagar kvar.
- Ny besökslogg för Lillstugan som bygger på faktisk gästnärvaro på Puck 2.
  Historiken sparas under `/data` och överlever omstarter. Korta passager
  filtreras bort och avbrott under 45 minuter räknas som samma vistelse.
- Den gamla `sports.py` är helt ersatt. Den skrev tillstånd via
  `POST /api/states` och innehöll hårdkodade matcher, poäng och resultat.
- Den gamla `stugsommar.py` är borttagen. Den returnerade fasta bokningsdatum
  oavsett vad DanCenters sida faktiskt sa.
- Startknapp för diskmaskinen tillagd i `jamjo_native.yaml`, byggd på
  `home_connect.start_selected_program`.

## 1.0.2

- Hastighetstest köas i stället för att lämna puckar låsta i "Mäter...".
  Tryck på flera puckar efter varandra fungerar nu; de körs ett i taget och
  visar "Köad" med sin plats i kön under tiden.
- Kön töms även när ett test misslyckas, så ingen puck kan fastna i mätläge.
- Fondens dagsutveckling blir "okänd" i stället för ett påhittat tal när
  kursförändringen inte går att läsa från kurskällan.
- Tar bort de hårdkodade reservvärdena för fondkurs, kursdatum och
  dagsutveckling i Avanza-grenen. Saknas kursen rapporteras ett fel i stället
  för en uppdiktad siffra.

## 1.0.1

- Publicerar fondens dagsutveckling i procent och kronor. Värdena beräknades redan
  i `funds.py` och skickades på MQTT, men saknade discovery-definition och blev
  därför aldrig till entiteter.
- Kopplar in poddbevakningen. `podcasts.py` fanns i paketet men importerades inte
  av något, så modulen kördes aldrig. Nu hämtas senaste avsnitt från Sveriges
  Radios API var 30:e minut och publiceras via MQTT discovery.
- Poddar utan verifierbar källa fylls inte längre med platshållartext. Ett program
  som inte svarar rapporteras i loggen i stället för att få ett påhittat avsnitt.
- Sveriges Radios `/Date(...)/`-tidsstämplar konverteras till ISO 8601.

### Nya entiteter

- `sensor.fondportfolj_daily_change_percent`
- `sensor.fondportfolj_daily_change_sek`
- `sensor.fond_<fond_id>_daily_change_percent` och `_daily_change_sek`
- `sensor.podd_sr_p3_dokumentar`, `sensor.podd_sr_ekot`, `sensor.podd_sr_usapodden`,
  `sensor.podd_sr_p1_dokumentar`, `sensor.podd_sr_sommar_i_p1`, `sensor.podd_sr_p3_krim`
- `sensor.senaste_poddavsnitt` och `sensor.podd_uppdaterad`

### Inte åtgärdat, medvetet

`sports.py` och `stugsommar.py` kopplades **inte** in. Modulerna innehåller
hårdkodade matchresultat, tabellplaceringar och bokningsdatum, och skriver dessutom
via `POST /api/states`, vilket ger entiteter som försvinner vid omstart. Att aktivera
dem som de ser ut skulle publicera påhittad data. De behöver skrivas om mot en
verklig källa först.

## 1.0.0

- Flyttar permanent drift till Home Assistant OS och använder Supervisor MQTT-service.
- Tar bort beroendet av en MQTT-användare och ett MQTT-lösenord i appens inställningar.
- Skapar verklig Tobias-närvaro, RSSI och ansluten puck från OpenWrt-stationstabellerna.
- Skapar verklig gästnärvaro i Lillstugan från anslutna klienter på Puck 2.
- Behåller befintliga `unique_id` och `entity_id` för nätverk, fonder och hastighetstester.
- Rättar enheter till `Mbit/s`, tidsstämplar till ISO 8601 och felaktig state class för pengar.
- Lägger till MQTT-availability så entiteter visar `unavailable` vid ett riktigt driftavbrott.
- Skapar en unik beständig OpenWrt-nyckel under `/data` och verifierar den på alla fyra puckar.
- Samlar alla tidigare saknade källmoduler i HAOS-appens paket.

## 0.5.1

- Använder samma svenska testserver i Växjö för jämförbara resultat från alla wifi-enheter.
- Provar automatiskt en andra svensk Växjö-server om den första inte ger ett komplett resultat.
- Undviker den felaktiga automatiska serverplaceringen i Ballerup.

## 0.5.0

- Manuell internetmätning från var och en av de fyra OpenWrt-enheterna.
- Visar nedladdning, uppladdning, svarstid, jitter, status och senaste mättid i Home Assistant.
- Endast ett bandbreddstest kan köras åt gången för att skydda 5G-anslutningen.
- Fasta MQTT-kommandon och förutsägbara entitets-ID:n för kontrollpanelen.

## 0.4.1

- Visar platser och roller i stället för de tekniska namnen puck1–puck4.
- Behåller interna MQTT-ID:n oförändrade så att historik och automationer fortsätter fungera.
- Visar begripliga mål och åtgärder i AI-förslagen.

## 0.4.0

- Byter standardmodell till `gpt-5.4-nano`.
- Kräver strukturerat AI-svar med en strikt lista över tillåtna förslag.
- Lägger till MQTT-entiteter för åtgärdsförslag, godkännande och avvisning.
- Utför aldrig en AI-föreslagen omstart utan ett separat knapptryck i Home Assistant.
- Lägger till 30 minuters giltighetstid och sex timmars spärr per puck.
- Blockerar SSH-åtgärder för offline-puckar och använder endast ett fast omstartskommando.

## 0.3.0

- Lägger till manuell, skrivskyddad nätverksanalys via OpenAI Responses API.
- Publicerar en MQTT-knapp och en analysentitet i Home Assistant.
- Skickar endast sammanfattade puckvärden utan MAC-adresser eller hemligheter.
- Begränsar analys till högst en gång per tio minuter som standard.

## 0.2.5

- Skickar firmwarens obligatoriska AD-skrivskydd med en ny RD-utmaning.
- Använder AD även vid utloggning så att ZTE-sessionen stängs korrekt.

## 0.2.4

- Använder ZTE:s GSM7-kodning för de fasta ASCII-varningstexterna.
- Visar routerns resultatkod om ett SMS-kommando avvisas.
- Loggar ut från ZTE efter varje SMS-försök så att webbsessionen inte lämnas låst.

## 0.2.3

- Skapar ZTE-webbsession innan SHA-utmaningen hämtas.
- Skickar samma AJAX-huvuden som routerns eget webbgränssnitt.
- Avvisar tom eller ogiltig inloggningsutmaning innan lösenordsförsök.

## 0.2.2

- Använder MC801A-firmwarens dubbla SHA-256-inloggning med lokal utmaning.
- Visar tydligare fel för fel lösenord, låsning och samtidig webbsession.

## 0.2.1

- Lägger till valfri, lokalt spärrad SMS-brygga för ZTE MC801A.
- SMS är avstängt som standard och accepterar bara fasta kommandon.
- Förenklar installationsbygget för Raspberry Pi 3.
- Kör Python utan buffring så att appens logg visas direkt.
## 0.6.0

- Ny separat fondportfölj med MQTT-sensorer för investerat belopp, värde och avkastning.
- Stöd för flera köp i samma fond och flera framtida fonder.
- Hämtar NAV och kursdatum från fondbolagets angivna fondsida var sjätte timme.
- Knapp i Home Assistant för att uppdatera fondkurser direkt.
# 1.0.62

- Tar bort modellgenererade länkar ur fördjupningens brödtext så att länkar endast visas i den
  separata, klickbara källistan.

# 1.0.61

- Tar emot fördjupningsbegäran från telefonappen för både nyheter och virala poster.
- Kör en källgrundad OpenAI-webbsökning i bakgrunden och sparar resultatet på nyhetsposten.
- Publicerar laddning, fel, svensk fördjupning och klickbara källor via Home Assistant.

# 1.0.60

- Tar emot intressant/inte intressant från telefonappen för både nyheter och virala poster.
- Sparar omdömena lokalt och använder dem som preferensexempel i kommande OpenAI-bedömningar.
- Visar sparade omdömen och en sammanräkning på Home Assistants nyhetssida.

# 1.0.59

- Lägger till MQTT-reglage för nyhetskällor, intressen, bortval, intervall, relevans, aviseringar, tyst tid och historik.
- Sparar ändringar från Home Assistant och tillämpar dem utan omstart.
- Lägger till manuell nyhetsuppdatering och status för inställningskommandon.
- Förbereder en egen Nyheter-dashboard med vyer för personligt urval, vanliga nyheter, viralt och inställningar.

# 1.0.58

- Aktiverar den rättade nyhetsmigreringen för redan installerade versioner.

# 1.0.57

- Rättar versionsmigreringen så gamla nyhetsposter och aviseringsposter verkligen rensas.

# 1.0.56

- Säkerställer att även internationella rubriker visas på svenska när en källa lämnar en engelsk rubrik.
- Rensar tidigare oöversatta nyhetsposter när den nya språkregeln tas i bruk.

# 1.0.55

- Delar nyhetsurval och trendförklaringar i separata strukturerade OpenAI-anrop.
- Avvisar ett trendresultat om modellen inte har förklarat samtliga sex inskickade trender.
- Tar bort en motsägelse i instruktionen som kunde göra viralsidan tom.

# 1.0.54

- Kräver en förklaring för sex aktuella Google Trends-poster i varje full analys så viralsidan inte blir tom.
- Visar en osäker trend med låg säkerhet men tillåter aldrig att den aviseras.
- Rensar äldre oöversatta poster en gång när de nya språkreglerna tas i bruk.

# 1.0.53

- Kräver svenska rubriker för vanliga internationella nyheter samtidigt som virala namn bevaras i original.
- Bedömer virala poster efter belagd trendstyrka i stället för personlig nyhetsrelevans.
- Kräver ett separat AI-beslut om att en post är aviseringsvärd; hög viralitet ensam kan aldrig ge en notis.

# 1.0.52

- Förhindrar avklippta OpenAI-svar när många internationella nyheter analyseras samtidigt.
- Ber modellen returnera endast poster som klarar visningsgränsen och ökar utrymmet för strukturerad JSON.

# 1.0.51

- Ger virala trender en separat, lägre visningsgräns utan att sänka den höga aviseringsgränsen.
- Balanserar urvalet mellan svenska nyheter, internationell politik, teknik, ekonomi och trendkällor.
- Lägger till BBC World, Technology och Business som internationellt underlag som OpenAI sammanfattar på svenska.

# 1.0.50

- Lägger till en konfigurerbar personlig nyhets- och trendbevakning i Home Assistant.
- Hämtar offentliga flöden från SVT, Ekot, Google Trends och Wikimedia och låter OpenAI välja bort brus.
- Bevarar virala termer i original men skriver sammanfattning, förklaring och svensk kontext på svenska.
- Publicerar endast poster med hög säkerhet som aviseringskandidater och begränsar antalet per dygn.
