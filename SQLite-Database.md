

    Popis: Relační databáze, vhodná pro strukturovaná data.

    Výhody: Efektivní pro složitější dotazy a rozsáhlejší data.

    Nevýhody: Vyžaduje psaní SQL dotazů, náročnější na správu.

    Ukázka kódu:

    kotlin
```
val dbHelper = MyDatabaseHelper(context)
val db = dbHelper.writableDatabase
val values = ContentValues().apply {
    put("column1", "value1")
}
db.insert("TableName", null, values)
```

Příklady použití: Aplikace s komplexními datovými strukturami, například seznamy položek.