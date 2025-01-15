# Struktura projektu
- MainActivity.kt – Hlavní obrazovka s kalendářem a seznamem událostí
- EventAdapter.kt – Adaptér pro zobrazení seznamu událostí
- DetailEventActivity.kt – Detail události s možností nahrát fotografie
- ImageAdapter.kt – Adaptér pro zobrazení obrázků v detailu události
- Event.kt – Datová třída reprezentující událost

#  Klíčové funkce
1. Správa událostí
- Přidání nové události
Uživatelské rozhraní umožňuje zadat název, datum a kategorii. Událost se uloží do seznamu a zobrazí v kalendáři.
- Úprava události
Možnost změnit název události přes dialogové okno.
- Mazání události
Každá událost má tlačítko pro smazání, po kliknutí je událost odstraněna.
2. Nahrávání fotek
- DetailEventActivity zobrazuje informace o události.
- Nahrávání více fotografií z galerie s pomocí Intent.ACTION_GET_CONTENT.
- Obrázky se zobrazují v horizontálním RecyclerView.
3. Ukládání dat
- Ukládání obrázků a událostí pomocí Room.

 # Průběh vývoje
1. Inicializace projektu: Nastavení Android projektu a základní UI.
2. Správa událostí: Implementace přidávání, mazání a úpravy událostí.
3. Detail události: Vytvoření nové aktivity pro detailní zobrazení události.
4. Nahrávání fotek: Implementace nahrávání více obrázků a jejich zobrazení.
