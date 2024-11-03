

Popis: Moderní způsob ukládání dat, který nahrazuje SharedPreferences.

Výhody: Založený na Kotlin Coroutines, bezpečný pro práci na pozadí.

Nevýhody: Potřeba porozumět práci s Coroutines.

Ukázka kódu:

kotlin
```
val dataStore = context.createDataStore(name = "settings")
```
Příklady použití: Ukládání uživatelských nastavení.