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
* Dodatočné materiály od zadávateľa - [Protokol](https://github.com/TIS2024-FMFI/serial-transformer/tree/main/Protocols)

## 1.5 Prehľad zvyšnej časti dokumentu

V druhej kapitole nazvanej “Všeobecný popis” je poskytnutý základný prehľad o produkte, jeho perspektíve a funkciách, ktoré podporujú efektívnu komunikáciu s teleskopom. Tretia kapitola s názvom “Špecifické požiadavky” detailne popisuje technické a funkčné požiadavky, ktoré musí systém splniť.

# 2 Všeobecný popis {#2}

## 2.1 Perspektíva produktu

Hvezdáreň FMFI UK prevádzkuje teleskop, ktorého súčiastky zodpovedné za pohyb časom degradujú, čo vedie k problémom pri snímaní fotografií s dlhšou uzávierkou kvôli pohybujúcim sa hviezdam. Naším cieľom je vyvinúť "blackbox", ktorý bude transformovať komunikáciu medzi riadiacim počítačom a controllerom motorov. Tento systém bude eliminovať chyby spojené s pohybom teleskopu a zabezpečí presné sledovanie hviezdnej oblohy.

Produkt bude fungovať v dvoch režimoch: manuálnom, kde používateľ môže priamo zasahovať do nastavení rýchlosti pohybu motorov, a automatickom, v ktorom bude nainštalovaná kamera na teleskope neustále sledovať pohyb oblohy a prispôsobovať rýchlosť motorov podľa aktuálnych podmienok. Týmto prístupom sa zvýši kvalita snímok a efektivita pozorovania v hvezdárni.

## 2.2 Funkcie produktu {#funkcie}

Produkt bude integrovaný do master-slave komunikácie medzi riadiacim procesorom a modulmi teleskopu. Jeho hlavnou úlohou bude filtrovať príkazy z prebiehajúcej komunikácie, ktoré ovládajú krokové motory pre osy RA a DEC. Na základe týchto filtrov bude systém dynamicky upravovať rýchlosť pohybu jednotlivých krokových motorov, čím umožní teleskopu presne sledovať vybranú časť nočnej oblohy a zachytiť snímku.

Dynamická úprava rýchlosti sa bude realizovať buď manuálne prostredníctvom grafického užívateľského rozhrania, kde používateľ môže zadať zmeny pre motory RA a DEC, alebo automaticky na základe údajov z Autoguider kamery. Táto kamera porovnáva snímky oblohy a zisťuje, ako sa obraz pohybuje, čím prispieva k presnej a efektívnej korekcii polohy teleskopu.


## 2.3 Používateľské role 

Používateľmi produktu budú výlučne vedci v hvezdárni FMFI UK, ktorí ho budú používať na prácu s riadením rýchlosti krokových motoroch teleskopu.

## 2.4 Všeobecné obmedzenia

Hlavným obmedzením produktu je rýchlosť a oneskorenie pri prijímaní paketov v komunikácii master-slave. Úlohou je nájsť správny časový bod na zastavenie kamery.

## 2.5 Predpoklady a závislosti

Potrebným  predpokladom je, že kamera bude aktívne komunikovať s portom a posielať údaje o svojej pozícii. Taktiež bude potrebné definovať, aké externé zariadenia a softvér budú s produktom komunikovať.

# 3 Špecifické požiadavky {#3}

1. Používateľ bude môcť nastaviť konštantu zrýchlenia, resp. spomalenia teleskopu.
2. Konštanta zrýchlenia spomalenia sa bude dať nastaviť ručne v konfiguračnom súbore PC softvéru alebo v dialógovom okne PC softvéru po vyžiadaní takejto možnosti z menu programu.
3. Používateľ bude môcť prepnúť medzi manuálnych konfigurovateľným módom a automatickým módom pomocou Autoguider kamery.
4. Pri manuálnom móde bude "blackbox" transformovať komunikáciu podľa nastavenej konštanty.
5. Pri automatickom móde bude "blackbox" transformovať komunikáciu podľa údajov z Autoguider kamery.

