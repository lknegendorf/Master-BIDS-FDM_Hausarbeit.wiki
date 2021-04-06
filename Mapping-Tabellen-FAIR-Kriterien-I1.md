Ein '-' beschreibt, dass kein Mapping/keine Änderung durchgeführt wird.

## Spalten
Bereich | Spalte | Terminologie | Code | Bezeichnung | Variablen
-------------|-----------|-----------|-----------|-----------|-----------
Patients | BIRTHDATE | SNOMED CT | 184099003 | Date of birth (observable entity) | ISO 8601
Patients | DEATHDATE | SNOMED CT | 399753006 | Date of death (observable entity) | ISO 8601
Patients | MARITAL | SNOMED CT | 365581002 | Finding of marital or partnership status (finding) | (siehe unten)
Patients | RACE | SNOMED CT | 372148003 | Ethnic group (ethnic group) | (siehe unten)
Patients | GENDER | SNOMED CT | 365873007 | Gender finding (finding) | (siehe unten)
Patients | BIRTHPLACE | SNOMED CT | 169812000 | Place of birth (observable entity) | -
Observations | DATE | SNOMED CT | 410672004 | Date property (qualifier value) | ISO 8601
Observations | PATIENT | - | - | - | -
Observations | CODE | LOINC (wo angegeben)| LOINC CODE | - | -
Observations | CODE | SNOMED CT (wo kein LOINC) | 273249006 | Assessment scales (assessment scale) | (siehe unten)
Observations | DESCRIPTION | LOINC | LOINC LONG COMMON NAME | - | -
Observations | VALUE | LOINC | LOINC VALUE | - | -
Observations | UNITS | LOINC | LOINC UNITS | - | -
Conditions | START | SNOMED CT | 410672004 | Date property (qualifier value) | ISO 8601
Conditions | STOP | SNOMED CT | 410672004 | Date property (qualifier value) | ISO 8601
Conditions | CODE | SNOMED CT | SCTID | - | -
Conditions | DESCRIPTION | SNOMED CT | SNOMED CT TERM | - | -
Medications | START | SNOMED CT | 410672004 | Date property (qualifier value) | ISO 8601
Medications | STOP | SNOMED CT | 410672004 | Date property (qualifier value) | ISO 8601
Medications | CODE | RxNorm | RXCUI | - | -
Medications | DESCRIPTION | RxNorm | RxNorm Full Name | - | -
Medications | DISPENSES | - | - | - | integer value
Medications | REASONCODE | SNOMED CT | SCTID | - | -
Medications | REASONDESCRIPTION | SNOMED CT | SNOMED CT TERM | - | -


## Variablen
### Patients-MARITAL
Original-Variable | Terminologie | Code | Bezeichnung
-------------|-----------|-----------|-----------
M | SNOMED CT | 87915002 | Married (finding) 
S | SNOMED CT | 125681006 | Single person (finding) 
(leer) | SNOMED CT | 160504008 | Marital state unknown (finding) 

### Patients-RACE
Original-Variable | Terminologie | Code | Bezeichnung
-------------|-----------|-----------|-----------
Alien | - | - | - 
asian | SNOMED CT | 315280000 | Asian - ethnic group (ethnic group)  
black | SNOMED CT | 315240009 | Black - ethnic group (ethnic group) 
native | SNOMED CT | 66920001 | Amerind (ethnic group) 
w | - | - | -
white | SNOMED CT | 185984009 | White - ethnic group (ethnic group)

### Patients-GENDER
Original-Variable | Terminologie | Code | Bezeichnung
-------------|-----------|-----------|-----------
F | SNOMED CT | 703118005 | Feminine gender (finding)
M | SNOMED CT | 703117000 | Masculine gender (finding) 

### Observations-CODE (wo kein LOINC angegeben)
Original-Variable | Terminologie | Code | Bezeichnung
-------------|-----------|-----------|-----------
DALY | SNOMED CT | 273249006 | Assessment scales (assessment scale)
QALY | SNOMED CT | 273724008 | Quality adjusted life years (assessment scale) 
QOLS | SNOMED CT | 273725009 | Quality of life scale (assessment scale) 