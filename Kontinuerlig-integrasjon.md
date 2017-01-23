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