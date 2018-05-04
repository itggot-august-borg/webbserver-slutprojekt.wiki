2018-03-15 
Idag har börjat med min projektbeskrivning. Jag har ingen jättestor bild av hur chatsystemet kommer se ut men dokumentet i classroom beskriver grundtanken. Jag har även gjort ett ER-diagram som också ligger i dokumentet. Jag påbörjade även sekvensdiagram men hade lite svårt att komma på hur det fungerar. Nästa gång skall jag göra klart sekvensdiagrammet och förmodligen ha en större plan om hur chatsystemet skall se ut och även påbörja det.

2018-03-22
Idag försov jag mig men jag fick gjort lite iallafall. Med lite hjälp kunde fattar jag nu hur sekvensdiagrammen för applikationen fungerar. Jag har under dagens lektion gjort ett sekvensdiagram för login-funktionen. Svårigheter jag stötte på var just relationen mellan klienten, servern och databasen. Nästa lektion skall jag börja konstruera applikationen från grunden då jag byggde den från gammal kod denna lektionen vilket bara var jobbigt.

2018-03-29
Utifrån feedbacken från mailet har jag idag gjort en idéskiss, konstruerat ett ER diagram då det gamla inte stämde och även gjort ett sekvensdiagram för chatfunktionen. Svårigheter var idag igen relationen i diagramen. Jag hann lite smått påbörja login funktionen till applikationen vilket jag även kommer fortsätta med nästa gång.

2018-04-12
Idag har jag skapat en databas till min login funktion. Med hjälp av en äldre funktion kunde jag repetera hur man med hjälp av sqlite och "SELECT" funktionerna använde databaserna till webbservern. Nästa gång skall jag förhoppningsvis bli klar med login-funktionen så jag sedan kan fortsätta med chatrummet.

2018-04-26
Idag har jag gjort klart login-systemet och det som återstod var funktionen för att registrera ett nytt konto som sedan lagrar värdena i databasen. Jag har även implementerad bcrypt för kryptera och skydda användaruppgifterna vilket var något lättare än vad jag trodde. Problem jag däremot stötte på var hur jag skulle implementera redirect funktionen när användaren angav rätt respektive fel lösernord och även om kontot inte finns. Jag löste problem ganska simpelt genom att man omredigeras till samma sida, loginsystemet. Nästa gång vilket är sista tillfället måste jag bli klar med chatfunktionen och förhoppningsvis fixa sessions till min applikation. 

2018-05-03
Kvar i min app var att göra chatsystemet. Jag började med att ordna sessions till min applikation då jag insåg att det inte var allt för svårt. Jag började även med chatsystemet och skapade en databas med lagrade samtalsämnen. Chatten har även den en databas som lagrar alla chatmeddelanden. När ett nytt samtalsämne uppdateras från databasen kommer alla chatmeddelandena rensas från chat-databasen.Jag ordnade även funktionen för en timern som sedan skall uppdatera samtalsämnet vilket var dagens svårighet. Efter jag letat lite hitta jag en rationell timer. Skapade sedan en variabel och skapade en funktion då tiden = 0 uppdateras och slumpas ett samtalsämne från databasen. 
