# Familjeappar – projektbeskrivning

Klistra in den här filen som första meddelande när du startar en ny chatt om
Familjeappar, så kan den fortsätta där förra slutade.

## Vad det är

Familjeappar är en startsida (PWA) för familjens appar, gjord så att min
dotter lätt hittar dem. Den läggs till på iPhonens hemskärm och har fyra kort:

- **Hushållsbudget** (Ledger): https://karmadonkey.github.io/Ledger/
- **Shoppinglista**: https://karmadonkey.github.io/Shoppinglist/
- **Utomlands** (Abroad): https://karmadonkey.github.io/Abroad/
- **Headspace**: https://karmadonkey.github.io/Headspace/

## Var den finns

- Repo: `KarmaDonkey/Familjeappar` (publikt), gren `main`.
- Live: https://karmadonkey.github.io/Familjeappar/ via GitHub Pages.
- Versionen står längst ner på sidan (v1.8 när den här filen senast uppdaterades).

## Filer

- `index.html`: allt i en fil, vanilla HTML, CSS och JS. Ljust och mörkt tema
  via CSS-variabler (följer telefonens inställning). Typsnitt IBM Plex Sans.
  Sedan v1.5 har sidan en tecknad akvarellbakgrund i art nouveau-stil, ritad i
  SVG direkt i filen: guldlinjer, jasmingrenar, gyllene älvor, en sjö med
  glittrande ljusgata, dimmiga berg och en Buddha som mediterar på en sten.
  Mörkt tema visar samma scen i kvällsljus med månsken på vattnet.
  Apparna visas som enfärgade brickor med en stor emoji: Ledger guld (💰),
  Shoppinglista rosa (🛒), Utomlands blågrön (✈️) och Headspace lila (🧠),
  två och två i ett rutnät. Klassen `wide` finns kvar för en bred bricka.
- `manifest.json`: PWA med `scope: "./"`, så appen gäller bara sin egen mapp.
- `sw.js`: service worker.
- `auth.html`: gemensam retursida för Microsoft-inloggningen (v1.8, på prov). Nya
  appar loggar in via den, så att bara en adress behöver finnas i Azure. Den
  skickar bara vidare till apparna i listan `APPS` i filen. Ledger, Abroad och
  Headspace använder den inte.
- `auth-test.html`: testsida för `auth.html`. Öppnas genom att trycka på
  versionsraden längst ner. Tas bort när testet är klart.
- `icons/`: 32, 180, 192 och 512 px. Ikonen är en teckning av en flicka med katt.
- `README.md`, `PROJEKT.md` (den här filen).

## Funktioner hittills

- Fyra app-brickor som länkar till Ledger, Shoppinglistan, Utomlands och Headspace.
- Knappen **"Dela Familjeappar"** visar och döljer en QR-kod med länken, så att
  någon annan kan skanna den med sin iPhone och lägga appen på hemskärmen.
  QR-biblioteket laddas från jsdelivr när knappen trycks.
- Ledger, Shoppinglistan, Utomlands och Headspace har en länk tillbaka ("← Familjeappar") till
  startsidan.

## Viktiga regler och saker att veta

- **Fråga alltid innan du börjar bygga.** Förklara först, bygg när jag säger till.
- Repot är publikt: inga nycklar eller hemligheter i koden.
- **Om jag tar bort en hemskärmsikon på iPhone kan appens lokala data
  försvinna.** Det gäller till exempel Ledgers personliga utgifter och
  Shoppinglistans Personlig-lista. Varna mig och se till att jag har
  säkerhetskopierat innan du föreslår något sådant, som att byta ikon och
  lägga till appen på nytt.
- Ikonbyte: tidigare förslag på ny ikon blev inte bra. Ändra inte ikonen utan
  att jag uttryckligen ber om det.
- Höj versionsnumret längst ner på sidan vid varje ändring.

## Relaterade projekt (andra chattar)

- **Shoppinglistan**, repo `KarmaDonkey/Shoppinglist`. Den har Supabase-synk,
  streckkodsskanning och Alexa-butlern "Gustaf".
- **Ledger**, repo `KarmaDonkey/Ledger`: hushållsbudgeten.
- **Utomlands**, repo `KarmaDonkey/Abroad`: viktiga uppgifter per land på resan
  (nödnummer, kontakter, anteckningar), med hjälparläge och PIN-skyddade
  privata uppgifter.
- **Headspace**, repo `KarmaDonkey/Headspace`: anteckningar, att göra-listor och
  larm, med synk i OneDrive och en delad familjemapp.
