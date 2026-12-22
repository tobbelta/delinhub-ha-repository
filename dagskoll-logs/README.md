# SigNoz Loggbrygga

Från 0.4.0 kan SigNoz vara enda historik för nya poster. Den befintliga
adressen och HA-integrationen behålls för telefon, klocka, bil och backend.
I direktläge sköter bryggan insamling, säkra kvittenser, sökregister och
åtgärder. Se [drift och återställning](DOCS.md) innan du byter läge.

Gemensam lokal driftlogg på Dell för Organizer, Home Assistant, puckarna och Pi.
I Jämjö byggs och körs tillägget privat på Dell som **`local_dagskoll_logs`**.
Den interna adressen är **`http://local-dagskoll-logs:8098`**. Öppna loggvyn
inne i Home Assistant för sökning, filter och källornas anslutningsstatus.

Tjänsten lagrar strukturerade händelser och filtrerad driftinformation.
Lösenord, nycklar, autentisering, råa hälsovärden och meddelandeinnehåll hör
inte hemma i loggen. Loggning fungerar utan molntjänst eller abonnemang.

Tillägget har egen version. Läs [källversionen](config.yaml) och
[ändringsloggen](CHANGELOG.md). Kontrollera installerad version och aktivt
leveransläge separat. Vid lokal installation byggs uppdateringar från
granskad Git-källa i HA:s lokala tilläggsmapp. Privata nycklar och loggdata
ligger utanför avbildningen och bevaras vid uppdatering. CI provar autentisering
från den verkliga insamlarprocessen under normal containerstart.

HA:s [separata MCP-gränssnitt](DOCS.md#fråga-ai-om-loggarna-via-home-assistants-mcp)
kräver en autentiserad HA-administratör. Läsverktygen ger citerbara
händelse-ID:n och en balanserad dygnsöversikt. Från 0.4.3 kräver även
HA-reläet administratör för inskickade loggar. Kontrollera klientkontona
innan uppgradering.

HA kan granska loggarna dagligen kl. 08.00 och manuellt, med förslag som
hänvisar till verkliga poster. En sådan AI-granskning kan använda bryggans budget.
Telefonens granskningskort infördes i apprelease 134.

En separat, uttrycklig administratörsåtgärd kan återuppta återförsök för en
felande logginsamlare. AI och MCP har fortsatt enbart läsrätt. Åtgärden ändrar
inga enheter, nätverksinställningar eller firmware.

Se Dokumentation för privat lokal installation, uppdatering och begränsningar.
