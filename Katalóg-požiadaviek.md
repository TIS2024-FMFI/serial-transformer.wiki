# 1 Úvod

## 1.1 Účel katalógu požiadaviek

Tento dokument opisuje všetku požadovanú funkcionalitu vyvíjaného projektu "Serial transformers". Je určený pre riešiteľov
projektu, zadávateľa a vyučujúceho predmetu Tvorba Informačných Systémov. Ide o záväznú dohodu na finálnom znení
požiadaviek medzi zadávateľom a riešiteľmi.

## 1.2 Rozsah produktu

Vyvinutý informačný systém bude slúžiť hvezdárni FMFI UK pri komunikácii s teleskopom.

Produkt má za úlohu predovšetkým zabezpečiť transformáciu sériovej komunikácie s controllerom motorov ktoré ovládajú pohyb teleskopu aby správne sledoval pohyb hviezdnej oblohy. 

## 1.3 Definície a skratky
* produkt - výsledné zariadenie, spĺňajúce stanovené požiadavky
* RA - right ascension, pohyb v smere východ-západ, zemepisná dĺžka
* DEC - declination, pohyb v smere sever-juh, zemepisná šírka
* telegram - packet komunikacie

## 1.4 Referencie

## 1.5 Prehľad zvyšnej časti dokumentu

[Kapitola 2](#2) slovne popisuje plánovaný produkt a jeho perspektívu. [Kapitola 3](#3) detailne opisuje požiadavky,
ktoré musí spĺňať produkt.

# 2 Všeobecný popis {#2}

## 2.1 Perspektíva produktu

Hvezdaren FMFI UK operuje s teleskopom ktoremu po case degraduju suciastky zodpovedne za jeho pohyb. Nie je mozne spravit fotografie s dlhsou uzavierkou kvoli pohybujucim sa hviezdam. Nas "blackbox" ma za ulohu transformovat komunikaciu medzi pocitacom a controllerom pre motory tak aby tuto chybu nuloval. Jeho operacia bude fungovat v dvoch modoch a to manualny a automaticky pomocou kamery nainstalovanej na teleskope.

# 3 Špecifické požiadavky {#3}

1. Návrh, zostrojenie zariadenia, pre zachytávanie master-slave komunikácie medzi riadiacim CPU a ostatnými modulmi teleskopu.
2. Zameranie sa na odchytávanie telegramov ovládajúcich krokové motory pohybu teleskopu, RA a DEC.
3. Navrhnutie softvéru pre zariadenie, ktorý bude dynamicky upravovať rýchlosť pohybu krokových motorov.
4. Možnosť manuálnej úpravy rýchlosti pohybu krokových motorov v softvéri.
5. Komunikácia s Autoguider kamerou pre automatické dynamické upravovanie rýchlosti pohybu krokových motorov.
