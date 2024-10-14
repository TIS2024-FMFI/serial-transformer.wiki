# 1 Úvod

## 1.1 Účel katalógu požiadaviek

Tento dokument vznikol v rámci predmetu "Tvorba informačných systémov" v akademickom roku
2024/2025 na Fakulte matematiky, fyziky a informatiky Univerzity Komenského v Bratislave. Dokument opisuje všetku požadovanú funkcionalitu vyvíjaného projektu "Serial transformers". Je určený pre riešiteľov projektu, zadávateľa a vyučujúceho predmetu "Tvorba informačných systémov" a jeho cieľom je poskytnúť záväznú dohodu o funkčnosti navrhovaného systému medzi zadávateľom a riešiteľmi.

## 1.2 Rozsah produktu

Vyvinutý informačný systém bude pripojený do komunikačného rozhrania medzi riadiacim počítačom a krokovými motormi teleskopu v hvezdárni FMFI UK. Hlavnou úlohou systému bude transformácia sériovej komunikácie tak, aby umožňovala dynamické úpravy rýchlosti motorov teleskopu, čím sa kompenzuje degradácia hardvéru a zabezpečí presnejšie sledovanie nočnej oblohy. Tieto úpravy budú vykonávané na základe špecifických pravidiel definovaných v konfiguračnom súbore.

## 1.3 Definície a skratky
* produkt - výsledné zariadenie, spĺňajúce stanovené požiadavky
* RA - right ascension, pohyb v smere východ-západ, zemepisná dĺžka
* DEC - declination, pohyb v smere sever-juh, zemepisná šírka
* telegram - packet komunikacie
* GUI - grafické používateľské rozhranie

## 1.4 Referencie
* Github repozitár projektu - [Serial Transformer](https://github.com/TIS2024-FMFI/serial-transformer)
* Stránka predmetu - [Tvorba informačných systémov](https://dai.fmph.uniba.sk/w/Course:Information_Systems_Development/sk)

## 1.5 Prehľad zvyšnej časti dokumentu

[Kapitola 2](#2) slovne popisuje plánovaný produkt a jeho perspektívu. [Kapitola 3](#3) detailne opisuje požiadavky,
ktoré musí spĺňať produkt.

# 2 Všeobecný popis {#2}

## 2.1 Perspektíva produktu

Hvezdáreň FMFI UK prevádzkuje teleskop, ktorého súčiastky zodpovedné za pohyb časom degradujú, čo vedie k problémom pri snímaní fotografií s dlhšou uzávierkou kvôli pohybujúcim sa hviezdam. Naším cieľom je vyvinúť "blackbox", ktorý bude transformovať komunikáciu medzi riadiacim počítačom a controllerom motorov. Tento systém bude eliminovať chyby spojené s pohybom teleskopu a zabezpečí presné sledovanie hviezdnej oblohy.

Produkt bude fungovať v dvoch režimoch: manuálnom, kde používateľ môže priamo zasahovať do nastavení rýchlosti pohybu motorov, a automatickom, v ktorom bude nainštalovaná kamera na teleskope neustále sledovať pohyb oblohy a prispôsobovať rýchlosť motorov podľa aktuálnych podmienok. Týmto prístupom sa zvýši kvalita snímok a efektivita pozorovania v hvezdárni.

## 2.2 Funkcie produktu {#funkcie}

Produkt bude pripojený do master-slave komunikácie medzi riadiacim CPU a modulmi teleskopu. Jeho úlohou bude vedieť vyfiltrovať spomedzi 
prebiehajúcej komunikácie telegramy, ktoré ovládajú krokové motory pre RA a DEC. Následne bude treba dynamicky upraviť rýchlosť pohybu 
jednotlivých krokových motorov, aby bol teleskop schopný byť zameraný na jednu určitú časť nočnej oblohy a vykonať snímku.

Dynamická úprava rýchlosti bude vykonávaná manuálne pomocou GUI, kde použivateľ zadá zmenu pre jednotlivé RA a DEC krokové motory, alebo 
automaticky za pomoci komunikácie s Autoguider kamerou, ktorá porovnáva snímky oblohy a z toho zisťuje ako obraz ubieha.

# 3 Špecifické požiadavky {#3}

1. Návrh, zostrojenie zariadenia, pre zachytávanie master-slave komunikácie medzi riadiacim CPU a ostatnými modulmi teleskopu.
2. Zameranie sa na odchytávanie telegramov ovládajúcich krokové motory pohybu teleskopu, RA a DEC.
3. Navrhnutie softvéru pre zariadenie, ktorý bude dynamicky upravovať rýchlosť pohybu krokových motorov.
4. Možnosť manuálnej úpravy rýchlosti pohybu krokových motorov v softvéri.
5. Komunikácia s Autoguider kamerou pre automatické dynamické upravovanie rýchlosti pohybu krokových motorov.
