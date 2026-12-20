# Overenie lokálneho Živého obrazu

## Rámik a Home Assistant

- Fyzicky overené na ESPink V2 s trojfarebným panelom GDEY075Z08 (800×480)
  a senzorom SHT4X. Ostatné pripravené prostredia sa overujú kompiláciou.
- Pri lokálnom nasadení vrátili oba varianty `timestampCheck` úplný PNG
  s `Timestamp` a `PreciseSleep`. Rámik stiahol a spracoval všetkých
  384 000 pixelov, obnovil displej a prešiel do spánku.
- Na paneli je odskúšané živé počasie z HA, svetlý aj tmavý režim a
  kalibrovaná plocha pasparty. [Fotografia a postup na X](https://x.com/jsuchal/status/2109289929003937909).
- Nezmenený `Timestamp` pri ďalšom prebudení preskočil refresh. Zmena
  servera sa zachovala po reštarte. Návrat na pôvodný CDN endpoint
  aj opätovné prepnutie na lokálny add-on prebehli bez nového flashovania.
- Pri miestnom prenose sériový log ukázal lokálny endpoint. Samostatný
  záznam prevádzky na routeri sa nerobil. OTA a partial refresh neboli
  fyzicky overené.

## Vydanie 0.3.7

Overenie softvéru je reprodukovateľné podľa [návodu a testov](README.md#testy-a-stav-overenia).
Regresné testy pokrývajú aj prechod cez čas predpovede, opakovanú lokálnu
hodinu a testovací obraz na šírku. Fyzické overenia vyššie sú z predchádzajúcich nasadení.

Surové logy, privátne nastavenia, kľúče a záloha flash sa nezverejňujú.
