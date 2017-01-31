# Introduksjon
MinVakt er en webapplikasjon utviklet til helsevesenet i Trondheim Kommune. Det er et system med oversikt over vaktlister og tilgjengelighet. Løsningen inneholder også muligheten for å bytte vakter.

# Table of contents  
### Krav  
* [Domenemodell](https://github.com/Eliassoren/ScrumProject/wiki#domenemodell)  
* [User stories](https://github.com/Eliassoren/ScrumProject/wiki#user-stories)  

### Brukertester  
* [Brukertesting](https://github.com/Eliassoren/ScrumProject/wiki#brukertesting)

### Systemdokumentasjon  
* [Arkitektur](https://github.com/Eliassoren/ScrumProject/wiki#arkitektur)  
* [Prosjektstruktur](https://github.com/Eliassoren/ScrumProject/wiki#prosjektstruktur)  
* [Klassediagram](https://github.com/Eliassoren/ScrumProject/wiki#klassediagram)  
* [Server-tjenester](https://github.com/Eliassoren/ScrumProject/wiki#server-tjenester)  
* [Databasemodell](https://github.com/Eliassoren/ScrumProject/wiki#databasemodell)  
* [Dokumentasjon av kildekode](https://github.com/Eliassoren/ScrumProject/wiki#dokumentasjon-av-kildekode)  
* [Installasjon og kjøring](https://github.com/Eliassoren/ScrumProject/wiki#installasjon-og-kj%C3%B8ring)  
* [Kontinuerlig integrasjon og testing](https://github.com/Eliassoren/ScrumProject/wiki#kontinuerlig-integrasjon-og-testing)  
* [Sikkerhet](https://github.com/Eliassoren/ScrumProject/wiki#sikkerhet) 



# Krav
### Domenemodell
![](https://i.gyazo.com/f9905e0808935cd5cb63b4cce5161add.png)

### User stories

**Sprint 1**

**Som bruker**  
**Ønsker jeg å logge inn**  
**Slik at jeg kan få tilgang til systemets funksjonalitet**   
Scenario: Logge inn for funksjonalitet  
Gitt at jeg har en bruker registrert i systemet   
Når jeg trykker på logg inn   
Så skal bli videresendt til oversikt over vakter  
Og få en feilmelding om e-post eller passord er feil  


**Som bruker**  
**Ønsker jeg å sjekke se mine egne vakter**  
**Slik at jeg kan se når jeg skal jobbe**   
Scenario: sjekke egne vakter  
Gitt at jeg er logget inn   
Og er en bruker av systemet  
Når du har logget inn   
Så kommer du direkte til en kalender med oversikt over egne vakter  
Og hvilke dager du skal jobbe  

**Som bruker**  
**Ønsker jeg å få oversikt dagens vakter**  
**Slik at jeg kan se hvem som er på vakt**  
Scenario: Sjekke vaktfordeling  
Gitt at jeg er logget inn  
Og og en bruker i systemet  
Når jeg trykker på den aktuelle dagen  
Så blir jeg sendt til et vindu med liste over ansatte på jobb  

**Som bruker**  
**Ønsker jeg å sette min vakt som ledig**  
**Slik at andre ansatte kan ta den**  
Scenario: Sette en egen vakt som ledig for andre  
Gitt at jeg er logget inn  
Og og en bruker i systemet  
Når jeg klipper på en valgt dag   
Så får jeg opp info om vakt og mulighet til å sette vakten som ledig  
Og da kan andre ansatte velge den aktuelle vakten  

**Som bruker**  
**Ønsker jeg å se hvilke vakter som er ledig**  
**Slik at jeg kan sette meg opp på flere vakter**  
Scenario: Se oversikt over ledig vakter  
Gitt at jeg er logget inn  
Og og en bruke  i systemet  
Når jeg klikker på “Ledig Vakter” i navigasjons menyen   
Så får jeg en oversikt over alle ledige vakter   
Og der kan jeg sette opp ønsket om å ta den  
Og så er det opp til Administrasjonen til å godkjenne byttet

**Sprint 2**

**Som bruker**   
**Ønsker jeg å ta en ledig vakt**  
**Slik at det ikke er manglende vakter på jobb**    
Scenario: Velge en ledig vakt og sette seg som tilgjengelig for aktuelle vakten  
Gitt at jeg har en bruker registrert i systemet   
Og at det er ledige vakter som passer min stilling  
Når jeg trykker på ledige vakter   
Så skal det være en liste med oversikt over ledige vakter som passer min stilling  
Og en mulighet til å sette meg opp på disse  

**Som bruker**   
**Ønsker jeg å sette meg som tilgjengelig**  
**Slik at administrasjonen kan sette meg opp på vakter ved behov**  
Scenario: Sette ulike datoer og tider som tilgjengelig for jobb  
Gitt at jeg ønsker å bli satt opp disse datoene  
Når jeg trykke på oversikten over tilgjengelighet  
Så skal jeg velge dager og tidspunkt   
Og få et vindu for å bekrefte at jeg har satt meg som tilgjengelig  

**Som admin**   
**Ønsker jeg å registrere ny bruker**  
**Slik at nye ansatte kan få bruker i systemet**  
Scenario: Lage en ny bruker  
Gitt at brukeren ikke har bruker fra før  
Når jeg trykker på ny bruker   
Så vil jeg komme til et vindu der jeg skriver inn nødvendig informasjon  
Og får en tilbakemelding på at brukeren er opprettet  

**Som admin**   
**Ønsker jeg å sette opp ny turnus**  
**Slik at alle vakter blir fordelt til ansatte**  
Scenario: Fordele vakter til ansatte  
Gitt at det er behov for nytt oppsett av vakter  
Når jeg trykker inn på vinduet for å sette opp turnus  
Så velger jeg hvilken bruker som skal jobbe hvilke dager og tidspunkt  
Og så får en melding om at turnus er satt opp riktig   

**Som admin**   
**Ønsker jeg å endre en vaktliste**  
**Slik at den blir riktig for ansatte**   
Scenario: Ønsker å endre vaktlisten  
Gitt at vaktlisten er feil, og må endres  
Når jeg er inne i vaktliste oppsettet kan jeg trykke på en vakt   
Så blir det mulig å endre den vakten  

**Som admin**   
**Ønsker jeg å endre en bruker**  
**Slik at bruker til enhver tid har riktig informasjon**  
Scenario: Ønsker å endre på en bruker  
Gitt at brukeren trenger å endre på eksisterende informasjon  
Når jeg har listen over alle ansatte kan jeg velge en bruker og endre informasjon  
Så blir det bekreftet når endringene er gjort  

**Som admin**   
**Ønsker jeg å godkjenne et vaktbytte**  
**Slik at den som har tatt en vakt blir godkjent for jobb**  
Scenario: Ønsker å godkjenne et vaktbytte  
Gitt at en ansatt har satt vakt som ledig  
Og en annen ansatt har sagt seg villig til å jobbe den vakten  
Når jeg er inne på administrasjons-siden  
Så velger jeg vaktbytte  
Og får der en liste over alle bytter som er til godkjenning, og der godkjenner en og en  

**Som bruker**   
**Ønsker jeg å sende inn vaktliste automatisk**  
**Slik at lønnsavdelingen kan regne ut lønn**  
Scenario: Ønsker jeg å sende inn oversikt over forrige måneds vakter  
Gitt at vakter er korrekt registrert  
Når det kommer på en forhåndsbestemt dato  
Så blir vaktlistene lukket   
Og listene blir automatisk sendt videre  

**Som bruker**   
**Ønsker jeg å endre brukerinfo**  
**Slik at bruker til enhver tid har riktig informasjon**  
Scenario: Ønsker å endre brukerinfo  
Gitt at jeg har feil informasjon  
Når jeg går inn på min egen profil  
Så velger jeg å endre informasjon  
Og skriver inn ny informasjon  

**Som bruker**   
**Ønsker jeg å ha oversikt over de ansatte**  
**Slik at jeg kan finne informasjon jeg trenger**  
Scenario: Ønsker oversikt over alle ansatte med informasjon  
Gitt at jeg er en bruker  
Når jeg trykker på alle ansatte   
Så vil jeg få opp en liste  
Og trykker jeg på en ansatt vil jeg få opp en oversikt med kontaktinfo  

**Som admin**   
**Ønsker jeg å godkjenne overtid**  
**Slik at det blir lagt inn i timelister**  
Scenario: Ønsker å godkjenne overtid  
Gitt at en bruker har registrert overtid  
Når jeg er inne på administrasjonssiden   
Så velger jeg overtid, der jeg får en oversikt over ansatte som har jobbet overtid  
Og velger hvilke jeg skal godkjenne  

**Som bruker**   
**Ønsker jeg å registrere overtid**  
**Slik at jeg får riktig lønn etter timer arbeid**  
Scenario: Ønsker å registrere overtid  
Gitt at jeg har jobbet mer enn 37,5 timer eller mer enn 8 timer på en dag  
Når jeg har jobbet overtid  
Så klikker jeg vaktlisten, trykker på en vakt  
Og derfra registrerer antall timer overtid  




**Som admin**   
**Ønsker jeg å registrere fravær**  
**Slik at timelistene blir riktig**  
Scenario: Ønsker å registrere fravær for en tidsperiode  
Gitt at jeg ikke møter til en oppsatt vakt eller ikke fullfører en vakt  
Når jeg har fravær  
Så klikker jeg på den aktuelle vakten i vaktliste vinduet  
Og registrerer fravær  



# Brukertester  
### Brukertesting

**Testplan**

1.	**Formål med brukertesten**
Finne ut hvordan brukergrensesnitt oppleves og om funksjonaliteten er brukervennlig.
2.	**Funksjonalitet som skal testes**
Kalendervisning, ta en ledig vakt, bytte bort en vakt og se oversikt over ledige vakter
3.	**System som ikke skal testes**
Legg til og rediger bruker
4.	**Sted og utstyr**
Bruker en Laptop og testene finner sted på Teknologibygget på Kalvskinnet
5.	**Timeplan**
Testen kjøres individuelt med en estimert tid på 15-20 minutter per test
6.	**Spørsmål**

Fra 1 - 6
* Hvordan passet fargene til utseende og i kommuniserende hensikt?
* I hvor stor grad vil du si at navigeringen var enkel?
* Fant du frem/gikk alt som forventet
* Hvor oversiktlig er kalendervisningen?
* I hvor stor grad var feilmeldingene til hjelp?
* Hvordan passet fargene til utseende og i kommuniserende hensikt?

**Testteam**
* Elias Brattli Sørensen
* Vegard Stenvik
* Olof Andreas Bergman

**Sammendrag**
Denne brukertestingen ble gjort som en del av Scrum-prosjektet. Rapporten nedenfor inneholder instruksjoner om hvordan testingen ble gjennomført og hvilke kommentarer og informasjon vi fikk ut av de ulike testene. Testbrukerne var i varierende alder og ikke alle var knyttet til fagfeltet. Dette for å både få logisk og teknisk tilbakemelding samt tanker rundt brukervennlighet fra brukere som ikke har MMI kunnskap. 

Brukeren ble vist siden vår med noen oppgaver som de skulle utføre og gi vurdering på noen spørsmål som var knyttet til brukeropplevelsen. Ut ifra testene endret vi på noen ting vi mente var gode og rimelige mangler. Utseende på radiobuttons der vi hadde en uoversiktlig fremstilling ble endret slik at rekkefølgen på teksten knyttet til hver knapp ble riktig og at oversikten over hver dag ble tydelig markert og vaktene bedre sortert. 

En gjennomgående kommentar var mangel på forklarende tekst så det ble tatt grep og flere av sidene fikk en tydeligere tilbakemelding på hva brukeren skulle gjøre.

Resultatene fra brukerne viser at MinVakt har et godt design med enkle måter å navigere mellom sider samt behagelige farger og løsninger. 





**Oppgaven**
Brukeren skal kunne få oversikt over egne vakter, mulighet til å bytte vakt, mulighet til å ta ledige vakter og se en liste over alle vakter. Videre blir det ikke gitt flere instruksjoner slik at slik at vi kan få et inntrykk av hvor intuitivt og oversiktlig brukergrensesnittet er.
1.	Log in 
2.	Kalender (Hva forventer du at du kan gjøre på denne siden?)
3.	Du skal bytte bort en vakt
4.	Du skal ta en ledig vakt
5.	Se oversikt over vakter


**Gjennomføring**
Brukertesten startet med en kort forklaring om systemet som skal testes og hva slags tilbakemeldinger vi ønsket. Først ble brukeren bedt om å følge en oppgaveliste nevnt i punktet over. Deretter ble brukeren spurt en rekke grunnleggende spørsmål knyttet til brukergrensesnitt til applikasjonen. Vi ønsket at brukeren skulle tenkte høyt slik at vi kunne observere hvordan brukeren resonerer seg frem til valgene. Testen ble gjennomført på en Laptop og svarene ble notert på ark. Sted for testen var Teknologibygget på Kalvskinnet.

**Resultater**

* Bruker 1:

Brukeren mente fargene var lite intuitive. Brukeren mener at grønn for” Ta Vakt” kommuniserer at det er lov å gjøre endringer, ettersom at det er en aksepterende farge. En vakt man vil bytte bort var grønn, men burde heller vært rød, da kommuniserer fargen at den” skal bort”.

Brukeren mente samtidig at det var lett å se hva man skulle gjøre og kalenderen var oversiktlig. En kommentar er at fargene kunne vært enda klarere. Skarpere skille mellom hver uke. 

En vakt som har en ansatt har samme farge som de skiftene som ikke har en vakt. Her skulle de ha forskjellige farger. Utheve hvilken dag som er valg og utheve hvor neste plass man skal trykke er hadde gjort systemet mer brukervennlig. 
På radiobuttons i Ledig vakt vinduet var teksten på feil side av knappet, teksten burde vært foran teksten sånn at det kom tydelig frem hvilken knapp som var til hvilken tekst. 

1.	Hvordan passet fargene til utseende og i kommuniserende hensikt? - 4
2.	I hvor stor grad vil du si at navigeringen var enkel? - 6
3.	Fant du frem/gikk alt som forventet? - 5
4.	Hvor oversiktlig er kalendervisningen? - 5
5.	I hvor stor grad var feilmeldingene til hjelp? - 2
6.	Hvordan passet fargene til utseende og i kommuniserende hensikt? - 2


* Bruker 2: 
Under ta en ledig vakt syntes brukeren at det burde være tydelig hvor det er ledige vakter. Det burde være tydelig om det er en dagvakt, kveldsvakt eller nattvakt som er ledig for ansatt å ta. 

Under ledige vakter kunne det vært et lite symbol istedenfor tekst i kalendervisningen. Dagens system har en rød skrift med antall ledige vakter, men bruker ønsker istedenfor en et symbol. På samme måte som det nå er en oversikt over ledige vakter, ønsker brukeren en oversikt over bytteforespørsel.

Under vinduet for å sette opp nye vakter kommenterte brukeren en søke knapp som ikke hadde noen funksjon. Brukeren ønsket også et synligere grensesnitt slik at det ble lett å se hvilke dager som var merket og hva man kunne gjøre på siden. Et forbedrings forslag fra brukeren sin side var tekstlige forklaringer slik at det var lett å forstå hva som skulle gjøres på siden. En indikator på hvor mange vakter som er laget hver dag og et pluss symbol for å forklare at man kan legge til vakter er andre ting som ble nevnt. 

1.	Hvordan passet fargene til utseende og i kommuniserende hensikt? - 6
2.	I hvor stor grad vil du si at navigeringen var enkel? - 4
3.	Fant du frem/gikk alt som forventet? - 4 
4.	Hvor oversiktlig er kalendervisningen? - 5
5.	I hvor stor grad var feilmeldingene til hjelp? - 4
6.	Hvordan passet fargene til utseende og i kommuniserende hensikt? - 5


* Bruker 3:

Brukeren var særdeles fornøyd med utseende og hvor enkelt design systemet hadde. Kalendervisningen sa brukeren ga en god oversikt over når en ansatt skulle jobbe, og ved bruk av farger på ledig vakter ble det tydelig at det var noe som var interessant for hver ansatt. En logisk kommentar brukeren påpekte var at det gir mer mening å registrere når man ikke er tilgjengelig, enn som systemet er nå der du registrerer alle tidspunkt en ansatt er tilgjengelig.

Feilmeldinger kunne vært enda bedre implementert på alle side unntatt log in slik at det kom tydelig frem hva som var feil. Nå kunne brukeren kun navigere mellom sider via menyen men ønsket å komme seg rundt i systemet på flere måter. Fargekoder kunne vært tydeligere som de ledige vaktene er grønne.

Bruker presiserer at det er gode løsninger for å sette opp vaktlister og liker håndteringen av vaktbytte.

1.	Hvordan passet fargene til utseende og i kommuniserende hensikt? - 6
2.	I hvor stor grad vil du si at navigeringen var enkel? - 4
3.	Fant du frem/gikk alt som forventet? - 5
4.	Hvor oversiktlig er kalendervisningen? - 6
5.	I hvor stor grad var feilmeldingene til hjelp? - 4
6.	Hvordan passet fargene til utseende og i kommuniserende hensikt? - 4


* Bruker 4: 

Brukeren var gjevt over tilfredsstilt med hvordan designet på nettsiden så ut. Men påpekte noen mangler under gjennomgang av demoen. På kalender visningen hadde en mulighet vært å legge til tekstlig uke istedenfor kun tall i kalenderen slik at det går klart frem hvilken uke det er. I januar begynner det da på uke 1 som lett kan tolkes som noe annet. Knapper istedenfor radiobutton på legge til vakter vinduet hadde i følge brukeren gjort et penere utseende. Ut ifra spørsmålene kommenterte brukere at det var lett å navigere mellom sidene og en oversiktlig meny.

1.	Hvordan passet fargene til utseende og i kommuniserende hensikt? - 5
2.	I hvor stor grad vil du si at navigeringen var enkel? - 5
3.	Fant du frem/gikk alt som forventet? - 5
4.	Hvor oversiktlig er kalendervisningen? - 5
5.	I hvor stor grad var feilmeldingene til hjelp? - 4
6.	Hvordan passet fargene til utseende og i kommuniserende hensikt? - 5


**Konklusjon**

Tilbakemelding fra brukere viser at MinVakt har et godt design med enkle måter å navigere mellom sider samt behagelige farger og løsninger. 

Gjennomgående er det mangler på tekstlige beskrivelser. Av brukertestene kom det godt frem at mange av funksjonene hadde blitt tydeligere og enklere å bruke om det var en beskrivelse knyttet til. 

Konklusjonen er at systemet treffer bra på utseende og funksjonalitet. Det var få kommentarer om logiske løsninger som kunne vært annerledes, men det meste gikk på små detaljer som gjør helheten enda bedre. Noen knapper som var misvisende fjernes som for eksempel søke-knapper under legge til vakter vinduet. 


# Systemdokumentasjon

### Arkitektur
![](https://i.gyazo.com/afe32c0f40b7f91e1fa26a63634f66ff.png)

### Prosjektstruktur
Under prosjektet ble Maven sin mappestruktur benyttet. Under finner du en liste av de viktigste rammeverkene og biblotekene som ble benyttet samt en skjermdump av mappestrukturen.

**Biblioteker/Rammeverk**
* Maven
* java.util.*
* java.sql.*
* jersey
* junit
* mokito
* mysql-connector
* javax.mail
* jquery
* jquery ui
* moment.js
* glassfish/tomcat
* jax-rs

![](https://i.gyazo.com/38c4efde93aa2966dd4959db4758f3fb.png)


![](https://i.gyazo.com/159a0d91cdd11acc7865b735d484d384.png)


![](https://i.gyazo.com/c8d19e196438e237b245cca411466e85.png)




### [Klassediagram](https://drive.google.com/open?id=0B7y3Ey5oRppKOUN5eWJmUUVSajA)

Klassediagram er tilgjengelig her: https://eliassoren.github.io/ScrumProject/Klassediagram.html

### Server-tjenester

**LoginService**  
* @POST - localhost:8080/MinVakt/rest  
     * **/login** - Innlogging  
     * **/lostpassword** - Glemt passord  
     * **/checktoken** - Sjekker token  



**UserService**  
* @GET - localhost:8080/MinVakt/rest/users  
     * **/id/{id}** - Henter ut brukerinformasjon ved hjelp av id  
     * **/{email}** - Henter ut brukerinformasjon ved hjelp av epost  
     * **/all** - Henter ut alle brukere  
     * **/{startTime}/{endTime}/{userId}** - Henter ut arbeidstimer for en gitt periode  
     * **/overtime/{userId}/{startTime}/{endTime}** - Henter ut overtidstimer for en gitt periode  
     * **/availability/{startTime}/{endTime}** - Henter ut tilgjengelige brukere  
     * **/available/{userId}/{date}** - Sjekker om en bruker allerede har ett skift en bestemt dag  
     * **/hours/{startTime}/{endTime}/{userId}** - Regner ut antall timer for en gitt  
     * **/absence/get/{startTime}/{endTime}** - Henter ut fravær for en gitt periode   

* @PUT - localhost:8080/MinVakt/rest/users  
     * Oppdaterer brukerinformasjon  
     * **/delete** - Setter en bruker som inaktiv  

* @POST - localhost:8080/MinVakt/rest/users
     * Oppretter en ny bruker  
     * **/available/{userId}/{start}/{end}** - Setter en bruker som tilgjengelig for en gitt periode  
     * **/overtime/{from}/{to}** - Setter overtid for en gitt periode  
     * **/absence/set/{userId}/{startTime}/{endTime}** - Setter fravær for en gitt periode  



**ShiftService**    
* @GET - localhost:8080/MinVakt/rest/shifts  
     * **/{shiftId}** - Henter ut skiftinformasjon om et enkelt skift  
     * **/{startTime}/{endTime}/{userId}** - Henter ut skiftinformasjon til en bestemt ansatt for en gitt periode  
     * **/{startTime}/{endTime}** - Henter ut skiftinformasjon til alle skift i en bestemt periode  
     * **/tradeable/{startTime}/{endTime}** - Henter ut alle skift som er markert med vaktbytte  
     * **/tradeable/{startTime}/{endTime}/{userId}** - Henter ut aller skift som er markert for vaktbytte for en bestemt bruker  
     * **/filter/{userId}/{userCategoryId}** - Filtrerer ut skift ut i fra type ansatt (Sykepleier, assistent, etc.)  
     * **/changeover** - Henter ut gammel og ny bruker som ønsker å bytte vakt  
     * **/overtime** - Henter ut alle overtidstimer som må godkjennes  
     * **/filter/{userId}/{userCategoryId}** - Filtrerer ut skift ut i fra type ansatt (Sykepleier, assistent, etc.)   
     * **/changeover** - Henter ut gammel og ny bruker som ønsker å bytte vakt  
     * **/overtime** - Henter ut alle overtidstimer som må godkjennes  
     * **/missingnurse/{startTime}/{endTime}** - Henter ut antall sykepleier som mangler på et skift for en gitt periode  
     * **/missinghealthworker/{startTime}/{endTime}** - Henter ut antall helsefagarbeidere som mangler på et skift for en gitt periode   

* @PUT - localhost:8080/MinVakt/rest/shifts  
     * Oppdaterer skiftinformasjon  
     * **/approveChange** - Setter et skift som godkjent etter vaktbytte, og endrer skiftinformasjon så det stemmer med ny bruker.  
     * **/approveOvertime** - Godkjenner overtid på et skift  

* @POST - localhost:8080/MinVakt/rest/shifts
     * Oppretter et nytt skift
     * **/assign/{shiftId}/{userId}** - Tildeler et skift til en bestemt bruker, hvis bruker ikke har et skift fra før av på den dagen  
     * **/approveOvertime** - Godkjenner overtid  
     * **/changeover/{shiftId}/{userId}** - Sender en forespørsel om vaktbytte  

* @DELETE - localhost:8080/MinVakt/rest/shifts  
     * Sletter et skift fra godkjent databasen  
     * **/rejectOvertime** - Underkjenner overtid på et skift  
     * **/delete** - Sletter et skift fra godkjent databasen som har vaktbytte forespørsel

### Databasemodell

![Imgur](http://i.imgur.com/lmz98sD.png)

### Dokumentasjon av kildekode
Kildekoden har dokumentasjon tilgjengelig her:
* [JAVADOC](https://eliassoren.github.io/ScrumProject/)


### Installasjon og kjøring

* Last ned og installer [GIT](https://git-scm.com/downloads) . Dette kreves for å laste ned prosjektet
* Last ned [Maven](https://maven.apache.org/download.cgi) . Dette kreves for å kjøre serveren.
* Følg [instalasjonsveiledningen](https://maven.apache.org/install.html)
* Gå til en mappe i mappestukturen på pc-en din, der du ønsker å laste ned de nødvendige filene for kjøring.
* Høyreklikk der du ønsker å laste ned filer og velg "Git bash here", eventuelt naviger dit i en terminal/skall.
* Skriv inn kommandoen i skallet: `git clone git@github.com:Eliassoren/ScrumProject.git`
* Legg til filen config.properties i `MinVakt/src/main/resources`
* Åpne filen og legg til brukernavn og passord som beskrevet i innleveringen.
* Etter at mappa har blitt klonet/nedlastet skriv inn kommandoen `cd ScrumProject/Minvakt` i komandoskallet
* Skriv inn `mvn tomcat:run` i komandoskallet.
* Hvis alt gikk bra skal du få en del tekst, der siste linje viser `INFO: Starting Coyote HTTP/1.1 on http-8080`
* Da skal serveren være opp å kjøre og du kan nå bruke nettsiden på localhost:8080/MinVakt/site

### Kontinuerlig integrasjon og testing
####Kontinuerlig integrasjon

Dette prosjektet er satt opp med kontinuerlig integrasjon gjennom Travis-CI med følgende konfigurasjon:

```yaml
language: java
sudo: false
install: /bin/true
script:
        - cd MinVakt
        - mvn verify
jdk:
  - oraclejdk8
branches:
   only:
      - master
      - development
notifications:
  slack: xxx
  email: false
```


###Status
Byggeloggen kan sees her: [byggelogg](https://travis-ci.org/Eliassoren/ScrumProject)

#### Testing
Alle de viktigste metodene som inneholder logikk har blitt testet slik at vi lettere kan fange opp når vi gjør endringer som ikke fungerer eller som forstyrrer andre deler av systemet.


Status på siste versjon: [![Build Status](https://travis-ci.org/Eliassoren/ScrumProject.svg?branch=master)](https://travis-ci.org/Eliassoren/ScrumProject)

<h1>Overall Coverage Summary </h1>
<table class="coverageStats">
  <tr>
    <th class="name">Package</th>
<th class="coverageStat 
">
  Class, %
</th>
<th class="coverageStat 
">
  Method, %
</th>
<th class="coverageStat 
">
  Line, %
</th>
  </tr>
  <tr>
    <td class="name">all classes</td>
<td class="coverageStat">
  <span class="percent">
    53.8%
  </span>
  <span class="absValue">
    (14/ 26)
  </span>
</td>
<td class="coverageStat">
  <span class="percent">
    13.6%
  </span>
  <span class="absValue">
    (34/ 250)
  </span>
</td>
<td class="coverageStat">
  <span class="percent">
    10.1%
  </span>
  <span class="absValue">
    (167/ 1659)
  </span>
</td>
  </tr>
</table>

<br/>
<h2>Coverage Breakdown</h2>

<table class="coverageStats">
  <tr>
    <th class="name  sortedAsc
">
<a href="index_SORT_BY_NAME_DESC.html">Package</a>    </th>
<th class="coverageStat 
">
  <a href="index_SORT_BY_CLASS.html">Class, %</a>
</th>
<th class="coverageStat 
">
  <a href="index_SORT_BY_METHOD.html">Method, %</a>
</th>
<th class="coverageStat 
">
  <a href="index_SORT_BY_LINE.html">Line, %</a>
</th>
  </tr>
  <tr>
    <td class="name">com.CardiacArray.restService.AuthFilter</td>
<td class="coverageStat">
  <span class="percent">
    33.3%
  </span>
  <span class="absValue">
    (1/ 3)
  </span>
</td>
<td class="coverageStat">
  <span class="percent">
    25%
  </span>
  <span class="absValue">
    (2/ 8)
  </span>
</td>
<td class="coverageStat">
  <span class="percent">
    5.4%
  </span>
  <span class="absValue">
    (3/ 56)
  </span>
</td>
  </tr>
  <tr>
    <td class="name">com.CardiacArray.restService.Mail</td>
<td class="coverageStat">
  <span class="percent">
    100%
  </span>
  <span class="absValue">
    (1/ 1)
  </span>
</td>
<td class="coverageStat">
  <span class="percent">
    50%
  </span>
  <span class="absValue">
    (1/ 2)
  </span>
</td>
<td class="coverageStat">
  <span class="percent">
    36.7%
  </span>
  <span class="absValue">
    (11/ 30)
  </span>
</td>
  </tr>
  <tr>
    <td class="name">com.CardiacArray.restService.data</td>
<td class="coverageStat">
  <span class="percent">
    25%
  </span>
  <span class="absValue">
    (2/ 8)
  </span>
</td>
<td class="coverageStat">
  <span class="percent">
    9.4%
  </span>
  <span class="absValue">
    (12/ 127)
  </span>
</td>
<td class="coverageStat">
  <span class="percent">
    21.6%
  </span>
  <span class="absValue">
    (55/ 255)
  </span>
</td>
  </tr>
  <tr>
    <td class="name">com.CardiacArray.restService.db</a></td>
<td class="coverageStat">
  <span class="percent">
    100%
  </span>
  <span class="absValue">
    (6/ 6)
  </span>
</td>
<td class="coverageStat">
  <span class="percent">
    14.6%
  </span>
  <span class="absValue">
    (7/ 48)
  </span>
</td>
<td class="coverageStat">
  <span class="percent">
    4.2%
  </span>
  <span class="absValue">
    (36/ 864)
  </span>
</td>
  </tr>
  <tr>
    <td class="name">com.CardiacArray.restService.rest</td>
<td class="coverageStat">
  <span class="percent">
    80%
  </span>
  <span class="absValue">
    (4/ 5)
  </span>
</td>
<td class="coverageStat">
  <span class="percent">
    23.5%
  </span>
  <span class="absValue">
    (12/ 51)
  </span>
</td>
<td class="coverageStat">
  <span class="percent">
    17.3%
  </span>
  <span class="absValue">
    (62/ 358)
  </span>
</td>
  </tr>
  <tr>
    <td class="name">com.CardiacArray.templateService</td>
<td class="coverageStat">
  <span class="percent">
    0%
  </span>
  <span class="absValue">
    (0/ 1)
  </span>
</td>
<td class="coverageStat">
  <span class="percent">
    0%
  </span>
  <span class="absValue">
    (0/ 8)
  </span>
</td>
<td class="coverageStat">
  <span class="percent">
    0%
  </span>
  <span class="absValue">
    (0/ 33)
  </span>
</td>
  </tr>
  <tr>
    <td class="name">com.CardiacArray.templateService.AuthFilter</td>
<td class="coverageStat">
  <span class="percent">
    0%
  </span>
  <span class="absValue">
    (0/ 2)
  </span>
</td>
<td class="coverageStat">
  <span class="percent">
    0%
  </span>
  <span class="absValue">
    (0/ 6)
  </span>
</td>
<td class="coverageStat">
  <span class="percent">
    0%
  </span>
  <span class="absValue">
    (0/ 63)
  </span>
</td>
  </tr>
</table>
</div>

### Sikkerhet

* Alle databaseklassene bruker PreparedStatement og set-metoder på input-parameterne. Dette forhindrer sql-injections ved at tekst-strengen blir kompilert før den sendes inn som en spørring.
* Cross-Site scripting blir hindret ved bruk av jQuery.
* Bruker må ha brukernavn og passord for å logge inn på webapplikasjonen.
* En token sjekkes regelmessig for å se om brukeren er aktiv, hvis inaktivitet for en hvis periode registreres - logges brukeren ut.