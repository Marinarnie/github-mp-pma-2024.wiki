Tato aplikace umožňuje uživatelům spravovat své události a přidávat k nim obrázky pomocí Android Media Pickeru. K ukládání a načítání dat využívá Room Database, zatímco zobrazování obrázků se realizuje pomocí RecyclerView.

Hlavní technologie a komponenty
1. Room Database – lokální databáze pro ukládání událostí a obrázků.
2. RecyclerView – zobrazování seznamu obrázků u události.
3. Android Media Picker – výběr obrázků z galerie (Android 13+).
4. Permissions Handling – kontrola a získání oprávnění ke čtení obrázků.

 Hlavní funkce aplikace
- Přidání události – uživatel zadá název, datum a kategorii.
- Výběr obrázků – pomocí Android Media Pickeru (podpora více obrázků).
- Uložení do databáze – URI obrázků se ukládají do Room Database.
- Zobrazení obrázků – RecyclerView načítá obrázky z databáze.