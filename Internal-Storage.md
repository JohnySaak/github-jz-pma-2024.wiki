

Popis: Ukládání souborů přímo do interního úložiště zařízení.

Výhody: Bezpečné, data nejsou přístupná jiným aplikacím.

Nevýhody: Omezené množství místa.

Ukázka kódu:

kotlin
```
val fileOutputStream = context.openFileOutput("myfile.txt", Context.MODE_PRIVATE)
fileOutputStream.write("Hello World".toByteArray())
fileOutputStream.close()
```
Příklady použití: Ukládání důvěrných informací.