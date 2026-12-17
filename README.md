# CarpLog – Johans karpfiske

Personlig karpfiskedagbok: dashboard, fiskelogg, fångstregistrering, sjöregister, foton och backup.
Svenska, SEK, metriska enheter, datum ÅÅÅÅ-MM-DD.

Appen är en enda HTML-fil utan byggsteg och utan server. Den kan installeras på iPhone som en app och fungerar offline.

## Filer

| Fil | Vad den gör |
|---|---|
| `index.html` | Hela appen (gränssnitt, logik, lagring) |
| `hero.jpg` | Bilden på översiktssidan |
| `manifest.webmanifest` | Gör att appen kan installeras med namn och ikon |
| `sw.js` | Service worker som gör appen tillgänglig offline |
| `icons/` | Appikoner för iPhone, Android och dator |
| `.nojekyll` | Säger åt GitHub Pages att servera filerna som de är |
| `.gitignore` | Hindrar att backupfiler med dina fångster råkar laddas upp |

## Lägg upp på GitHub Pages

1. Skapa ett repo på github.com, till exempel `carplog`.
2. Klicka på **uploading an existing file** och dra in **alla filer och mappen `icons`** från den här mappen.
   Filer som börjar med punkt (`.nojekyll`, `.gitignore`) kan vara dolda i Utforskaren. Visa dolda filer eller skapa dem direkt på GitHub (**Add file → Create new file**).
3. Klicka på **Commit changes**.
4. Gå till **Settings → Pages**. Välj **Deploy from a branch**, branch **main**, mapp **/ (root)** och klicka på **Save**.
5. Efter en minut eller två finns appen på `https://<ditt-användarnamn>.github.io/carplog/`.

GitHub Pages är gratis för publika repon. För ett privat repo med Pages krävs GitHub Pro.
Koden blir publik i ett publikt repo, men **dina fångster ligger inte i koden**. De sparas bara på din enhet.
Bilden `hero.jpg` blir däremot publik. Byt ut den om du inte vill det.

## Installera på iPhone

1. Öppna adressen i **Safari**.
2. Tryck på **Dela** och välj **Lägg till på hemskärmen**.
3. CarpLog får en egen ikon, öppnas i helskärm och fungerar utan uppkoppling.

Installera alltid appen på hemskärmen. iOS kan rensa data för webbplatser som inte används på ett tag, men installerade appar undantas.

## Var sparas data?

- **GitHub-versionen** sparar allt på enheten (IndexedDB), så appen fungerar även offline.
  Med **synk via GitHub** (se nedan) delar dator och telefon samma dagbok.
- **claude.ai-versionen** sparar i molnet och synkas mellan enheter.

## Synk mellan dator och telefon (via GitHub)

Dina data sparas i ett **eget privat repo**, till exempel `carplog-data`, skilt från appens repo.

1. **Skapa datarepot:** **+** → **New repository**. Döp det till `carplog-data`, välj **Private**, kryssa i **Add a README** och klicka på **Create repository**.
2. **Skapa en nyckel:** profilbild → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
   - **Repository access:** *Only select repositories* → `carplog-data`
   - **Permissions → Repository permissions → Contents:** *Read and write* (inget annat)
   - Välj lång giltighetstid och klicka på **Generate token**. Kopiera nyckeln.
3. **Koppla appen:** öppna CarpLog och gå till **Mer → Synk mellan enheter**. Fyll i användarnamn, `carplog-data` och nyckeln och klicka på **Koppla och synka**.
4. **Upprepa steg 3 på telefonen** med samma nyckel. Spara den till exempel i iCloud-nyckelringen eller Anteckningar med lås.

Så fungerar synken:
- Ändringar skickas automatiskt några sekunder efter att du sparat, och hämtas när appen öppnas eller kommer tillbaka i förgrunden. Knappen **Synka nu** finns också.
- Utan uppkoppling sparas allt på enheten och synkas nästa gång du har nät.
- Data ligger i `data/carplog.json` och bilder i `photos/` i datarepot. Varje synk blir en commit, så du får full historik.
- Om samma post ändras på två enheter innan synk vinner den senaste ändringen.
- Nyckeln sparas bara i webbläsaren på respektive enhet och ger bara åtkomst till datarepot. När den går ut skapar du en ny och klistrar in den igen.

Flytta data mellan versioner eller enheter med backup:

1. Öppna **Mer → Exportera backup** i den version som har dina data. Du får filen `carplog-backup-ÅÅÅÅ-MM-DD.json` med alla sjöar, pass och fångster, bilderna inräknade.
2. Öppna **Mer → Importera backup** i den andra versionen och välj filen.
   Poster med samma id skrivs över. Inget annat tas bort.

**Exportera en backup regelbundet**, till exempel efter varje fisketur, och spara den i iCloud Drive, OneDrive eller liknande.
Lägg inte backupfilerna i ett publikt repo, eftersom de avslöjar dina sjöar.

## Uppdatera appen

1. Ersätt `index.html` i repot med den nya versionen.
2. Ändra `VERSION` i `sw.js`, till exempel `carplog-v2` till `carplog-v3`.
3. Öppna appen två gånger på telefonen så laddas den nya versionen.

Dina data påverkas inte av uppdateringar.

## Det som återstår (kräver extern tjänst eller konfiguration)

| Funktion | Status |
|---|---|
| Väderprognos | Kommer i steg 4. På GitHub Pages kan appen hämta prognos direkt från Open-Meteo, utan API-nyckel. |
| AI-funktioner (Carp ID, Carp Forecast) | Steg 5. Fungerar i claude.ai-versionen. GitHub-versionen skulle kräva en egen API-nyckel och en server, eftersom en nyckel aldrig får ligga i en publik HTML-fil. |
