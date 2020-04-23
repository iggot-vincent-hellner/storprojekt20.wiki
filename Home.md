# 2020-01-30

## Har gjort:
Gjort klart ER-Diagramet och skapat den färdiga databasen. Han även gjort så att man kan skapa låstas filer. Hjälpte även till att testa Elias hemsida genom att skapa ett konto och ladda upp några filer.

## Vad är svårt:
Inget är egentligen svårt, det är bara lite tråkigt att starta upp projektet och göra dem första sakerna så det går lite långsamt nu i början.

## Ska göras:
Nästa gång ska jag skapa filsystem och göra så att man kan ladda upp riktiga filer. Även påbörja någon form av CRUD.

-----------------------------------------------------------------------------------------------------------------------

# 2020-02-06

## Har gjort:
Gjort det möjligt att ladda upp filer. Dessa filer hamnar sedan i ett filystem under mappen korresponderande till använderens user_id. Det är även möjligt att ta bort filer, hittils är det inte möjligt att ändra på filnamnen o.s.v så en fullständig CRUD interface är ännu inte skapad.  

## Vad är svårt:
Jag hade lite problem med att ladda upp filer när en user var ny och inte ännu hade sin egen user_id mapp där deras filer laddas upp. Detta löste jag genom att skapa en funktion som både skapade mappen och sedan laddade upp filen. Detta gjordes med hjälp av rubys FileUtils klass. 

## Ska göras:
Nästa gång ska jag förhoppningsvis skapa en fil klass som kommer att sammanlänkas med databasen. Min förhoppning är att detta ska göra det lättare flr användare att dela filer med varandra. Fil klassen ska även kunna skapa unika url:s, ungefär som att "hämta en delbar länk" på dropbox eller google drive. Man kan därefter skicka den unika länker till folk som man ska ge tillgång till filen. Sedan ska jag även fixa många-till-många kardinalitet så att flera users kan ha tillgång till filerna direkt i sitt konto utan att använda den speciella länken.  

-----------------------------------------------------------------------------------------------------------------------

# 2020-02-20

## Har gjort:
Lagt del av koden i model.rb och skapat en File class som inte gör så mycket än.

## Vad är svårt:
Inte så mycket men jag hjälper folk mer än vad jag jobbar på mitt egna projekt så hinner inte med så mycket.

## Ska göras:
Fortsätta filklassen

-----------------------------------------------------------------------------------------------------------------------

# 2020-02-27

## Har gjort:
Bestämt mig för att inte ha en filklass eftersom det försvårar saker. Även om jag skulle vilja ha en klass som har ansvar för att skapa en unik url till filerna. Det blir svårare eftersom klasserna inte sparas när webbsidan stängs ner och därför hade jag behövt läsa in och återskapa klasserna från databasen och om all info ändå finns där kändes det onädigt att ha en klass med bara en metod när man istället kan ha en funktion. Jag har gjort så att när klasser skapas så synkroniseras filsystemet med databasen genom att även skapa en file entry i files table. Man kan även ta bort filer därifrån. Jag har även börjat med många till många kardinaliet genom att skapa en "share_file" funktion i model.rb. 

## Vad är svårt:
Inte så mycket

## Ska göras:
Göra klart många till många relationstabellen så att man kan börja dela filer. 


-----------------------------------------------------------------------------------------------------------------------

# 2020-03-19

## Har gjort:
Gjort klart många-till-många relationstabellen och gjort så att man kan dela filer. Hittils är koden lite "hacky" eftersom jag tar fram filnmanet och via det kollar id:n på filen istället för att ta file_id direkt från databasen. Anledningen till detta är för att jag använder Dir.glob för att få fram filnamnen i mappen. Det jag istället bör göra är att ta filnamnen från databasen och skriva ut dem. Koden ser ut så eftersom jag inte hade filerna i databasen till en början.

## Vad är svårt:
Jag har skrivit koden lite wonky så jag borde fixa den så den blir lite mer stuckturerad innan jag fortsätter.

## Ska göras:
Fixa koden så den blir snyggare och lättare att bygga vidare på. Alltså arkitekturen på koden. Sen ska jag lägga till så att filerna kan delas med en unik url. Efter det ska jag lägga till felhantering eftersom det kommer krävas till url systemt så då kan jag lika gärna fixa fil-url systemt först och fixa all felhantering i ett svep. Måste även göra så att man kan byta filnamn (redigera delen av CRUD) och även göra så att man kan byta lösenord vilket också har att göra med CRUD.  

-----------------------------------------------------------------------------------------------------------------------

# 2020-04-02

## Har gjort:
Jag har skapat systemet för att kunna generara unika-urler till filerna, det som generaras har en extremt liten risk att inte vara unikt så jag måste dock lägga till en lite felhantering för att se så att den faktiskt är unik. Genom att gå till /file/:file_url så kan man se namnet på filen och man kan ladda ner den. Jag har även gjort så att folk som har filen delade till sig kan ladda ner den och se en eventuell url till den om en sådan har skapats av ägaren. Jag har även återskapat mitt er-diaram eftersom det förra försvann

## Vad är svårt:
Lite osäker på hur ER-diagrammet ska se ut när man har en 1 till många relation (alltså filägaren äger många filer) samtidigt som det finns en många till många relation mellan filerna och användarna (flera filer kan vara delade med flera användare). Men jag tror att det blev rätt.

## Ska göras:
Främst finslipning så som felhantering och en möjligthet att se alla filer som är publika för att kunna ladda ner dem. Även att man ska se storlek och filtyp på filen man laddar ner. Man ska även kunna byta lösenord och filnamn. Även Yardoc ska göras. Jag ska även se över så att jag använder RESTFUL fullt ut.


-----------------------------------------------------------------------------------------------------------------------

# 2020-04-23

## Har gjort:
Gjort så att man kan se alla filer i en /file route. Även gjort en del felhantering och använt mig av before block för att få mer DRY kod. Även gjort så att visa users är premium och kan därmed ändra på alla filer, detta är son en admin roll men tyckte detta var lite roligare. 

## Vad är svårt:
Går lite långsamt fram men inget är svårt just nu

## Ska göras:
Yardoc samt cooldown och andra säkerhetsåtgärder. Slutligen kolla igenom allting och ändra lite småsaker så att den följer RESTFUL och liknande fullt ut, och även se så jag inte missat någonting.

