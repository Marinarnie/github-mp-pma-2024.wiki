# Struktura projektu  
- **MainActivity.kt** – Hlavní obrazovka s kalendářem a seznamem událostí.  
- **EventAdapter.kt** – Adaptér pro zobrazení seznamu událostí.  
- **DetailEventActivity.kt** – Detail události s možností nahrát fotografie.  
- **ImageAdapter.kt** – Adaptér pro zobrazení obrázků v detailu události.  
- **Event.kt** – Datová třída reprezentující událost.  

# Klíčové funkce  
## 1. Správa událostí  
- **Přidání nové události** – Uživatelské rozhraní umožňuje zadat název, datum a kategorii. Událost se uloží do seznamu a zobrazí v kalendáři.  
- **Úprava události** – Možnost změnit název události přes dialogové okno.  
- **Mazání události** – Každá událost má tlačítko pro smazání, po kliknutí je událost odstraněna.  

## 2. Nahrávání fotek  
- **DetailEventActivity** zobrazuje informace o události.  
- Nahrávání více fotografií z galerie s pomocí **Intent.ACTION_GET_CONTENT**.  
- Obrázky se zobrazují v horizontálním **RecyclerView**.  

## 3. Ukládání dat  
- **Room Database** – Ukládání obrázků a událostí pomocí Room.  
- URI obrázků se ukládají do databáze a načítají pro zobrazení.  

# Průběh vývoje  
1. **Inicializace projektu** – Nastavení Android projektu a základního UI.  
2. **Správa událostí** – Implementace přidávání, mazání a úpravy událostí.  
3. **Detail události** – Vytvoření nové aktivity pro detailní zobrazení události.  
4. **Nahrávání fotek** – Implementace nahrávání více obrázků a jejich zobrazení.  

# Hlavní technologie a komponenty  
1. **Room Database** – Lokální databáze pro ukládání událostí a obrázků.  
2. **RecyclerView** – Zobrazování seznamu obrázků u události.  
3. **Android Media Picker** – Výběr obrázků z galerie (Android 13+).  
4. **Permissions Handling** – Kontrola a získání oprávnění ke čtení obrázků.  

# Hlavní funkce aplikace  
- **Přidání události** – Uživatel zadá název, datum a kategorii.  
- **Výběr obrázků** – Pomocí **Android Media Pickeru** (podpora více obrázků).  
- **Uložení do databáze** – URI obrázků se ukládají do **Room Database**.  
- **Zobrazení obrázků** – **RecyclerView** načítá obrázky z databáze.  