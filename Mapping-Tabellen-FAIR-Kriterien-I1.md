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
asien | SNOMED CT | 315280000 | Asian - ethnic group (ethnic group)  
black | SNOMED CT | 315240009 | Black - ethnic group (ethnic group) 
native | SNOMED CT | 66920001 | Amerind (ethnic group) 
w | - | - | -
white | SNOMED CT | 185984009 | White - ethnic group (ethnic group)

### Patients-GENDER
Original-Variable | Terminologie | Code | Bezeichnung
-------------|-----------|-----------|-----------
F | SNOMED CT | 703118005 | Feminine gender (finding)
M | SNOMED CT | 703117000 | Masculine gender (finding) 
