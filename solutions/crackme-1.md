# Lösung für CrackMe #1 – mein Reverse-Engineering

<details>
<summary>Spoiler-Warnung</summary>

## 1. Erste Hürde: Die JAR läuft auf modernen JDKs nicht

Die JAR ist mit **Stringer 3.0.9** obfuskiert (siehe `META-INF/MANIFEST.MF`). Ein direkter Start mit JDK 21 bricht ab:

```
Caused by: java.lang.NoSuchFieldException: modifiers
    at java.lang.Class.getDeclaredField(Class.java:2784)
    at crackme.dup2_x2.jf.o(Unknown Source)
```

Der Obfuscator greift über Reflection auf das heute entfernte Feld `java.lang.Class.modifiers` zu (`--add-opens` hilft nicht, das Feld existiert gar nicht mehr). Ich habe daher ein **JDK 8** benutzt; damit startet die JAR normal:

```
$ java -jar "CrackMe #1.jar" 123
Sorry, but your combination was wrong
```

## 2. Die Obfuskierung verstehen

CFR dekompiliert die Klassen nur teilweise. Alle Aufrufe laufen über `invokedynamic`:

```java
private static Object pa(Object lookup, Object name, Object type) {
    return new ConstantCallSite(
        ((MethodHandles.Lookup) lookup)
            .unreflect(jf.a(Integer.valueOf((String) name, 32)))
            .asType((MethodType) type));
}
```

Der **Name der `invokedynamic`-Instruction** ist eine Base32-Zahl (z. B. `lj0mbm`, `-6259ll`, `1cssmbj`). `jf.a(int)` bildet diese IDs über eine Hash-Tabelle auf echte `java.lang.reflect.Method`-Objekte ab. Ich habe alle 39 IDs aus den Constant Pools extrahiert und mit einem kleinen Java-Programm durch `jf.a()` gelöst. Auszug:

| ID | aufgelöste Methode |
|---|---|
| `lj0mbm` | `java.lang.reflect.Method.invoke(Object, Object[])` |
| `-a5d9kb` | `crackme.dup2_x2.a.d(long)` |
| `-1pkr9kh` | `java.lang.reflect.Field.get(Object)` |
| `-6259ll` | `java.lang.Character.charValue()` |
| `1cssmbj` | `java.lang.Integer.intValue()` |
| `-19k39lo` | `java.lang.String.toCharArray()` |
| `uqimad` | `java.lang.String.intern()` |

Damit wird der dekompilierte Code lesbar: `Main.pa("lj0mbm", m, args)` heißt schlicht `m.invoke(receiver, args)`.

Zusätzlich habe ich `Main.pa` mit ASM gepatcht, sodass jeder Reflection-Aufruf protokolliert wird. Der Trace bestätigt u. a., dass die Meldungen aus dem Feld `Main.d` kommen und dass `"XVCe"` als Vergleichswert auftaucht.

## 3. Der Algorithmus

Nach dem Entwirren der Aufrufe bleibt folgende Prüflogik (in normalem Java geschrieben):

```java
int target = "XVCe".hashCode();          // = 2706432

for (int code = 1; code != 0; code++) {   // alle 32-Bit-int-Werte außer 0
    int temp = code;
    int crc  = code << 8;

    while (temp > 1) {
        if (-(temp % 2) == 0) {           // temp gerade
            temp >>= 1;                   // arithmetisches Shift
        } else {
            temp ^= 2;
            if (crc << 2 == 0) break;
            temp--;
        }

        crc = (crc << temp) ^ (temp % 5); // 32-Bit-Overflow ist Absicht!
        if (crc << 2 == temp) {
            temp ^= 6;
        }
    }

    if (crc == target) {
        System.out.println(code);         // gültiger Key
    }
}
```

Wichtig ist die **exakte 32-Bit-`int`-Semantik** von Java: `<<` verwendet nur die unteren 5 Bits des Shift-Werts und `>>` ist ein arithmetisches Shift. In Python/Java mit `long` rechnet man sonst an der Prüfung vorbei.

Der Zielwert ist `"XVCe".hashCode() = 2706432`.

## 4. Keygen

```java
public class Keygen1 {
    public static void main(String[] args) {
        int valid = "XVCe".hashCode();
        int found = 0;
        for (int code = 1; code != 0; code++) {
            int temp = code;
            int crc = code << 8;
            while (temp > 1) {
                if (-(temp % 2) == 0) {
                    temp >>= 1;
                } else {
                    temp ^= 2;
                    if (crc << 2 == 0) break;
                    temp--;
                }
                crc = (crc << temp) ^ (temp % 5);
                if (crc << 2 == temp) temp ^= 6;
            }
            if (crc == valid) {
                System.out.println(code);
                if (++found >= 5) break;
            }
        }
    }
}
```

Der Keygen läuft auf JDK 8 in gut einer Minute bis zu den ersten Treffern; er erzeugt die Keys also selbst, statt das Programm zu bruten.

## 5. Gültige Keys: genau 128 Stück

Die gültigen Keys bilden eine **vollständige arithmetische Folge mit Schritt 2²⁴ = 16777216**:

```
key(k) = -2147473076 + k * 16777216      für k = 0, 1, ..., 127
```

Das sind exakt **128** Werte, alle negativ, von `-2147473076` bis `-16766644`.
Der Abstand erklärt sich dadurch, dass `crc = code << 8` nur die unteren 24 Bits des Eingabewerts übernimmt: das höchste Byte des `code` fällt beim Shift heraus, sodass das Hinzufügen von 2²⁴ die berechnete Prüfsumme unverändert lässt.

Die ersten Glieder:

```
-2147473076
-2130695860
-2113918644
-2097141428
-2080364212
```

Ich habe eine Reihe von Folgengliedern (u. a. auch das letzte, `-16766644`) gegen die **unveränderte Original-JAR** geprüft:

```
$ java -jar "CrackMe #1.jar" -1962923700
Congratulations, you entered the right comination
```

Geprüft und akzeptiert wurden u. a.:
`-2147473076`, `-2130695860`, `-2113918644`, `-2097141428`,
`-2080364212`, `-2063586996`, `-2046809780`, `-2030032564`,
`-2013255348`, `-1996478132`, `-1979700916`, `-1962923700`,
`-1946146484`, `-1929369268`, `-1912592052`, `-1895814836`, `-16766644`.

Zum Vergleich: Nicht-Folgenglieder wie `-2147473077`, `-1111111111`, `-1` oder `2147483647` werden abgelehnt.

## 6. Randnotiz

Die originale JAR benötigt JDK 8 bis 11. Unter JDK 12+ lässt sie sich nicht starten; das ist ein Problem des Stringer-Obfuscators, nicht der Prüflogik.

</details>
