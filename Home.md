# Barevné rozlišení kalendářových událostí dle přiřazené barvy klienta v Android aplikaci

## Co tutoriál obsahuje?
Zaměříme se na vytvoření jednoduchého kalendáře do mobilní Android aplikace. V tomto kalendáři v rámci aplikace budou jednotlivé záznamy roztřízeny barevně dle klienta, pod kterého konkrétní záznam spadá.

Cílem je propojení datového modelu klientů a událostí s uživatelským rozhraním vytvořeným pomocí Jetpack Compose. Barvy jsou pevně přiřazeny jednotlivým klientům a události je po nich dědí. Případná změna barvy klienta pak ovlivňuje všechny události, které jsou ke klientovi přiřazené.

## Využití v praxi
V praxi jde o využití například v aplikaci pro plánování foto-video produkce pro vícero klientů. Dejme příklad tří klientů - Galeri (G), Restaurace (R) a Bar (B). Každý klient v aplikaci má mnoho naplánovaných produkčních událostí a aplikace je chce zobrazit a barevně rozlišit dle barev. Pro lepší orientaci zvolíme, že Galerie bude nést zelenou barvu, Restaurace červenou a Bar modrou.

## Struktura tutoriálu
* Příprava projektu
* Datový model klientů a událostí
* Práce s barvami
* Vytvoření kalendáře
* Dynamické barevné rozlišení
* Interakce s kalendářem
* Testování a závěr

## Použité technologie
* Android Studio
* Kotlin
* Jetpack Compose
* Material Design 3

## Výsledná aplikace
Výsledkem bude funkční ukázková aplikace s měsíčním kalendářem, barevnými indikátory událostí a seznamem naplánovaných aktivit pro daný den.