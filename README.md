# Boligformidlingssystem – gruppe96

Semesterprosjekt i emnet **PROG1003 – Objektorientert programmering** ved NTNU.

## Beskrivelse

Et boligformidlingssystem skrevet i C++ som lar brukeren administrere kunder, soner og boligoppdrag. Systemet støtter to boligtyper: leiligheter og eneboliger.

Funksjonalitet:
- Registrere, redigere og slette kunder med kontaktinformasjon og soneinteresser
- Opprette og administrere soner (geografiske områder)
- Legge til og administrere boligoppdrag (leilighet eller enebolig) per sone
- Søke etter boliger som matcher kunders ønsker
- Persistent lagring av alle data i `.DTA`-filer

## Klassehierarki

```
Bolig  (basisklasse)
└── Enebolig  (avledet klasse)

Sone   (inneholder Bolig-objekter)
└── Soner  (std::map over alle soner)

Kunde  (én kunde)
└── Kunder  (std::list over alle kunder)
```

## Filstruktur

```
prog1003-project/
├── main.cpp
├── global.h / global.cpp
├── Const.h / Enum.h
├── LesData3.h / LesData3.cpp
├── Kunde.h / Kunde.cpp
├── Kunder.h / Kunder.cpp
├── Sone.h / Sone.cpp
├── Soner.h / Soner.cpp
├── Bolig.h / Bolig.cpp
├── Enebolig.h / Enebolig.cpp
├── KUNDER.DTA
├── SONER.DTA
└── Dokumenter/
```

## Bygging og kjøring

```bash
g++ -o exec *.cpp
./exec
```

## Datalagring

Alle data leses fra og skrives til `KUNDER.DTA` og `SONER.DTA` ved henholdsvis oppstart og avslutning av programmet. Filformatet er dokumentert i `Dokumenter/DTA fil format og eksempel.pdf`.