SharedPreferences

    Popis: Ukládání jednoduchých dat v klíč-hodnota párech, vhodné pro nastavení a konfigurace aplikace.

    Výhody: Snadné použití, rychlé.

    Nevýhody: Nevhodné pro velké množství dat nebo složité datové struktury.

    Ukázka kódu:

    kotlin
...
val sharedPref = context.getSharedPreferences("MyPrefs", Context.MODE_PRIVATE)
val editor = sharedPref.edit()
editor.putString("key", "value")
editor.apply()
...
Příklady použití: Ukládání uživatelských nastavení nebo stavů.