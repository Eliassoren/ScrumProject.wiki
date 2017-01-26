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
