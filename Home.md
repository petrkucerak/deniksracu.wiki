# O projektu

_Tato wiki patří k verzi 1.0.0: https://github.com/petrkucerak/deniksracu/releases/tag/1.1.0_

## Motivace

*Představte si, že jste v Praze na procházce, ale najednou vás přepadne potřeba si zajít na velkou. Co uděláte? Není nic jednoduššího než vytáhnout mobilní telefon, přejít na stránku [deniksracu.online](http://deniksracu.online) a podívat se, jaká nejkvalitnější a nejbližší toaleta může vyřešit váš problém.*

## About

Cílem semestrální práce je vytvořit prototyp k aplikaci Deník sráčů.

Cílem aplikace je vytvořit mapu s databází záchodů a jejich hodnocením. Uživatelé by měli mít možnost hodnotit a přidávat vlastní záchody.

# Technický popis

## Mapa stránek

- úvodní stránka
- aplikace
- stránka s formulářem

## Popis funkcionality

### Typy stránek

#### Úvodní stránka

Cílem této stránky je informovat o projektu, seznámit návštěvníky s myšlenkou a konceptem celého projektu. Statická stránka.

#### Aplikace

Mapa zobrazující polohu uživatele a záchody přidané na mapu. K vykreslování je využito frameworku Svelte a pro vykreslování map open-source balíčku Leaflet.

#### Formulář

Jednoduchý form na generování jsonu s infromacemi o místu. Statická stránka s kódem umějícím generovat json formát.

### Přidání nového záchodu

Aby celá aplikace mohla běžet bez serveru, probíhá veškeré vykreslování na straně uživatele. Data jsou do mapy importována ze souboru obsahující data ve JSON formátu.

V tuto chvíli je si třeba si vygenerovat data pomocí formuláře a následně je nahrát do repozitáře manuálně. V budoucnu je plán tento proces zautomatizovat pomocí GitHub Acctions.

