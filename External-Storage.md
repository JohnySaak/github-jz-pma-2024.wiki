Popis: Ukládání souborů na SD kartu nebo jiné externí úložiště.

Výhody: Více místa pro uložení dat.

Nevýhody: Data mohou být přístupná i jiným aplikacím.

Ukázka kódu:

kotlin
```
val file = File(context.getExternalFilesDir(null), "myfile.txt")
file.writeText("Hello World")
```
Příklady použití: Ukládání souborů, které mohou být sdíleny s jinými aplikacemi.