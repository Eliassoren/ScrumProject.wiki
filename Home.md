# Introduksjon
MinVakt er en webapplikasjon utviklet til Trondheim Kommune. Det er et system med oversikt over vaktlister og tilgjengelighet. Løsningen inneholder også muligheten for å bytte vakter.

# Table of contents  
### Krav  
* [Domenemodell](https://github.com/Eliassoren/ScrumProject/wiki#domenemodell)  
* [User stories](https://github.com/Eliassoren/ScrumProject/wiki#user-stories)  

### Brukertester/konseptuelle modeller  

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
**Ønsker jeg å sette meg som tilgjenglig**
**Slik at administrasjonen kan sette meg opp på vakter ved behov**
Scenario: Sette ulike datoer og tider som tilgjengelig for jobb
Gitt at jeg ønsker å bli satt opp disse datoene
Når jeg trykke på oversikten over tilgjenglighet
Så skal jeg velge dager og tidspunkt 
Og få et vindu for å bekrefte at jeg har satt meg som tilgjenglig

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



# Brukertester/konseptuelle modeller
Beskriv brukertester som er foretatt og eventuelle konseptuelle modeller for brukergrensesnitt som
er brukt.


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
* glassfish/tomcat
* jax-rs

![](https://i.gyazo.com/38c4efde93aa2966dd4959db4758f3fb.png)


![](https://i.gyazo.com/159a0d91cdd11acc7865b735d484d384.png)


![](https://i.gyazo.com/c8d19e196438e237b245cca411466e85.png)




### [Klassediagram](https://drive.google.com/open?id=0B7y3Ey5oRppKOUN5eWJmUUVSajA)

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
     * **/{startTime}/{endTime}/{userId}** - Henter ut arbeidstimer for en gitt periode  
     * **/overtime/{userId}/{startTime}/{endTime}** - Henter ut overtidstimer for en gitt periode  
     * **/availability/{startTime}/{endTime}** - Henter ut tilgjengelige brukere  
     * **/available/{userId}/{date}** - Sjekker om en bruker allerede har ett skift en bestemt dag  

* @PUT - localhost:8080/MinVakt/rest/users  
     * Oppdaterer brukerinformasjon  
     * **/delete** - Setter en bruker som inaktiv  

* @POST - localhost:8080/MinVakt/rest/users
     * Oppretter en ny bruker  
     * **/available/{userId}/{start}/{end}** - Setter en bruker som tilgjengelig for en gitt periode  
     * **/overtime/{from}/{to}** - Setter overtid for en gitt periode  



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

* @PUT - localhost:8080/MinVakt/rest/shifts  
     * Oppdaterer skiftinformasjon  
     * **/approveChange** - Setter et skift som godkjent etter vaktbytte, og endrer skiftinformasjon så det stemmer med ny bruker.  

* @POST - localhost:8080/MinVakt/rest/shifts
     * Oppretter et nytt skift
     * **/assign/{shiftId}/{userId}** - Tildeler et skift til en bestemt bruker, hvis bruker ikke har et skift fra før av på den dagen  
     * **/approveOvertime** - Godkjenner overtid  
     * **/changeover/{shiftId}/{userId}** - Sender en forespørsel om vaktbytte  

### Databasemodell

![Imgur](http://i.imgur.com/lmz98sD.png)

### Dokumentasjon av kildekode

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
* Da skal serveren være opp å kjøre og du kan nå bruke nettsiden.

### Kontinuerlig integrasjon og testing
#Kontinuerlig integrasjon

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


Status på siste versjon: [![Build Status](https://travis-ci.org/Eliassoren/ScrumProject.svg?branch=master)](https://travis-ci.org/Eliassoren/ScrumProject)

### Sikkerhet

* Alle databaseklassene bruker PreparedStatement og set-metoder på input-parameterne. Dette forhindrer sql-injections ved at tekst-strengen blir kompilert før den sendes inn som en spørring.
* Cross-Site scripting blir hindret ved bruk av jQuery.
* Bruker må ha brukernavn og passord for å logge inn på webapplikasjonen.
* En token sjekkes regelmessig for å se om brukeren er aktiv, hvis inaktivitet for en hvis periode registreres - logges brukeren ut.
