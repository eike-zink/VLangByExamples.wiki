Um eine [Type-Alias](https://github.com/vlang/v/blob/master/doc/docs.md#type-aliases) zu definieren, wird die folgende Syntax verwendet `type NewType = ExistingType`.

Bei einem [Sum-Type](https://github.com/vlang/v/blob/master/doc/docs.md#sum-types) können unterschiedliche Datentype in einem Datentyp zusammengefasst werden.

Beispiel (aus der Dokumentation zu VLang entnommen):

``` v
struct Moon {}

struct Mars {}

struct Venus {}

type World = Mars | Moon | Venus

sum := World(Moon{})
assert sum.type_name() == 'Moon'
println(sum)
```

Dabei gibt die Funktion `type_name` den Namen des Datentypen zurück.