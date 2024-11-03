Popis: Abstrakce nad SQLite, která usnadňuje práci s databází pomocí objektově orientovaného přístupu.

Výhody: Snadná integrace, lepší správa dat.

Nevýhody: Potřeba porozumět anotacím a architektuře.

Ukázka kódu:

kotlin
```
@Entity
data class User(
    @PrimaryKey val uid: Int,
    @ColumnInfo(name = "first_name") val firstName: String?,
    @ColumnInfo(name = "last_name") val lastName: String?
)
```
Příklady použití: Projekty s potřebou relační databáze a ORM.