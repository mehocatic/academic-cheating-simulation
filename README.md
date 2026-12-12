# Širenje varanja na fakultetu

Agentni model u NetLogo-u koji simulira širenje akademskog varanja među
studentima jedne generacije kroz četiri godine studija.

Projekat iz predmeta Modeliranje i simulacije (FIT UNMO, 2026/27).
Autori: Meho Ćatić i Aiša Redžić.

## Sadržaj repozitorija

- `model/siranje-varanja.nlogox` - NetLogo 7.0.4 model (kod, interfejs, Info tab, BehaviorSpace eksperiment).
- `web/siranje-varanja.html` - samostalna HTML stranica sa simulacijom: animirana scena škole, grafikoni i poređenje scenarija S1-S5.
- `docs/pregled-za-profesora.docx` - kratak pregled modela za profesora.
- `docs/opis-modela.docx` - detaljan opis modela.

## Kako pokrenuti

1. Otvoriti `model/siranje-varanja.nlogox` u NetLogo 7.0.4.
2. Kliknuti `setup`, zatim `go` (staje nakon 48 mjeseci) ili `go (1 mjesec)`.
3. Za ponovljiv pojedinačni run uključiti `fiksno-sjeme?`; za BehaviorSpace ga ostaviti isključenog.
4. Scenariji S1 do S5 su u BehaviorSpace-u (Tools > BehaviorSpace, eksperiment `scenariji-S1-S5`, 10 ponavljanja).

## Model ukratko

1 tick = 1 mjesec, ispitni rok svakih 6 tickova, simulacija staje nakon 48 tickova.
Studenti (pokretni) imaju sklonost varanju, integritet, znanje i ocjenu; nastavnici (4, nepokretni)
imaju strogoću, tj. šansu otkrivanja; studenti su povezani mrežom prijateljstava.

- Student-student: sklonost se približava sklonosti slučajnog prijatelja.
- Nastavnik-student (ispitni rok): student ne vara, vara neuhvaćen ili vara uhvaćen; kazna smanjuje sklonost
  uhvaćenog, prijateljima pola kazne, a uz javnu kaznu svima malo.

## Napomena o pretpostavkama

U kodu su pretpostavke označene sa `[PRETP.]` (formule šanse pokušaja i otkrivanja, ograničavanje vrijednosti
na 0..1, način pravljenja mreže, definicija `varao?` te klizači `prirast-znanja`, `tezina-ocjene`, `nagrada-varanja`).
Za njih nema izvora i treba ih kalibrirati. Reference iz opisa modela (McCabe i Treviño 1993; Carrell i sar. 2008;
Ljevak i sar. 2021; Tittle i Rowe 1973; Kiralj 2022; Science 2026) treba provjeriti i dopuniti prije predaje.
