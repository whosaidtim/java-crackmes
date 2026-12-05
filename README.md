# Java-CrackMes

Eine Sammlung von Java-CrackMes von **noverify** / **graxcoding**.

> Die ursprüngliche README findest du hier: [README-ORIGINAL.md](README-ORIGINAL.md)

## Starten

```bash
java -jar "CrackMe #1.jar" <key>
```

Falls das nicht funktioniert:

```bash
java -cp "CrackMe #1.jar" <Klasse mit main-Methode> <key>
```

Ziel ist es, einen funktionierenden Key zu finden – nicht durch Bruteforce des Programms, sondern durch Schreiben eines Keygens (der nicht länger als 30 Sekunden laufen sollte) oder durch Berechnen des Keys von Hand. Nur den Key abzugeben reicht nicht: Bitte erkläre, wie du ihn gefunden hast, und lege den Keygen bei (falls du einen verwendet hast). Lösungen kannst du per Issue einreichen.

**Hinweis zu CrackMe #1:** Die JAR ist mit Stringer obfuskiert und benötigt ein JDK ≤ 11 (getestet mit JDK 8). Unter JDK 12+ startet sie nicht.

## Übersicht

| CrackMe | Datei | Schwierigkeit | Geschätzte Zeit | Beschreibung | Key-Format | Lösung |
|---|---|---|---|---|---|:---:|
| #1 | [`CrackMe #1.jar`](CrackMe%20%231.jar) | ★★★☆☆ | 1 Stunde | Nervige Obfuskation | 32-Bit-int | [✓](#crackme-1) |
| #2 | [`CrackMe #2.jar`](CrackMe%20%232.jar) | ★★★☆☆ | 1,5 Stunden | Nervige Obfuskation | 32-Bit-int | ✗ |
| #3 | [`CrackMe #3.jar`](CrackMe%20%233.jar) | ★★★★☆ | 6 Stunden | Dynamische Invokation | 64-Bit-long | ✗ |
| #4 | [`CrackMe #4.jar`](CrackMe%20%234.jar) | ★★☆☆☆ | 45 Minuten | Einfach, aber trickreich | 16 Hex-Zeichen | [✓](#crackme-4) |
| #5 | [`CrackMe #5.jar`](CrackMe%20%235.jar) | ★★★★★ | 5 Stunden | Nervige Subroutinen | Hex | ✗ |
| #6 | [`CrackMe #6.jar`](CrackMe%20%236.jar) | ★★★☆☆ | 2,5 Stunden | Ein Schloss aufknacken | alphanumerisch | ✗ |
| #7 | [`CrackMe #7.jar`](CrackMe%20%237.jar) | ★☆☆☆☆ | 30 Minuten | Für Anfänger | Hex | ✗ |

Die ausführlichen Lösungen liegen zusätzlich in [`solutions/`](solutions/).

---

<a name="crackme-1"></a>

## CrackMe #1 – Lösung

<details>
<summary>⚠️ Spoiler: Lösung für CrackMe #1 aufklappen</summary>

### 1. Erste Hürde: Die JAR läuft auf modernen JDKs nicht

Die JAR ist mit **Stringer 3.0.9** obfuskiert (siehe `META-INF/MANIFEST.MF`). Ein direkter Start mit JDK 21 bricht ab:

```
Caused by: java.lang.NoSuchFieldException: modifiers
    at java.lang.Class.getDeclaredField(Class.java:2784)
    at crackme.dup2_x2.jf.o(Unknown Source)
```

Der Obfuscator greift über Reflection auf das heute entfernte Feld `java.lang.Class.modifiers` zu (`--add-opens` hilft nicht, das Feld existiert gar nicht mehr). Mit einem **JDK 8** startet die JAR normal.

### 2. Die Obfuskierung verstehen

Alle Aufrufe laufen über `invokedynamic`:

```java
private static Object pa(Object lookup, Object name, Object type) {
    return new ConstantCallSite(
        ((MethodHandles.Lookup) lookup)
            .unreflect(jf.a(Integer.valueOf((String) name, 32)))
            .asType((MethodType) type));
}
```

Der Name der `invokedynamic`-Instruction ist eine Base32-Zahl (z. B. `lj0mbm`, `-6259ll`, `1cssmbj`). `jf.a(int)` bildet diese IDs über eine Hash-Tabelle auf echte `java.lang.reflect.Method`-Objekte ab. Ich habe alle 39 IDs aus den Constant Pools extrahiert und mit `jf.a()` aufgelöst:

| ID | aufgelöste Methode |
|---|---|
| `lj0mbm` | `java.lang.reflect.Method.invoke(Object, Object[])` |
| `-a5d9kb` | `crackme.dup2_x2.a.d(long)` |
| `-1pkr9kh` | `java.lang.reflect.Field.get(Object)` |
| `-6259ll` | `java.lang.Character.charValue()` |
| `1cssmbj` | `java.lang.Integer.intValue()` |
| `-19k39lo` | `java.lang.String.toCharArray()` |
| `uqimad` | `java.lang.String.intern()` |

Damit wird `Main.pa("lj0mbm", m, args)` schlicht zu `m.invoke(receiver, args)`. Zusätzlich habe ich `Main.pa` mit ASM gepatcht, um jeden Reflection-Aufruf zu protokollieren; der Trace bestätigt `"XVCe"` als Vergleichswert.

### 3. Der Algorithmus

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

Wichtig ist die exakte 32-Bit-`int`-Semantik von Java: `<<` verwendet nur die unteren 5 Bits des Shift-Werts, `>>` ist ein arithmetisches Shift. Mit `long` oder in Python ohne Maskierung rechnet man an der Prüfung vorbei.

### 4. Keygen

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

### 5. Gültige Keys: genau 128 Stück

```
key(k) = -2147473076 + k · 16777216,  k = 0…127
```

Alle sind negativ, von `-2147473076` bis `-16766644`. Der Abstand von 2²⁴ erklärt sich dadurch, dass `crc = code << 8` nur die unteren 24 Bits übernimmt; das höchste Byte fällt beim Shift heraus.

Die ersten Glieder:

```
-2147473076
-2130695860
-2113918644
-2097141428
-2080364212
```

Verifiziert gegen die unveränderte Original-JAR wurden u. a. `-2147473076`, `-1962923700`, `-1895814836` und `-16766644`. Nicht-Folgenglieder wie `-2147473077`, `-1111111111` oder `2147483647` werden abgelehnt.

Vollständige Lösung: [`solutions/crackme-1.md`](solutions/crackme-1.md)

</details>

---

<a name="crackme-4"></a>

## CrackMe #4 – Lösung

<details>
<summary>⚠️ Spoiler: Lösung für CrackMe #4 aufklappen</summary>

### 1. Überblick

Die JAR ist klein (drei Klassen) und mit Threadtear deobfuskiert (`Deobfuscated-By: Threadtear (dev)` im Manifest). Sie läuft unter JDK 8:

```
$ java -jar "CrackMe #4.jar" 2E00D4B2F2370B7D
Welcome user bcc35187ae96dcad! You were successfully logged in!
Tell me if you liked it at twitter: @graxcoding
```

### 2. Der Trick mit den zwei `main`-Methoden

CFR verwechselt die beiden Methoden; der Bytecode klärt es:

```java
// JVM-Einstieg: main(java.lang.String[])
public static void main(java.lang.String[] args) {
    if (args.length > 0) {
        BigInteger x   = new BigInteger(args[0], 16);                       // original
        BigInteger rev = new BigInteger(
            new StringBuilder(args[0]).reverse().toString(), 16);          // umgedreht

        // Bytecode: x, rev, dup_x1, swap, xor, pop
        // -> xor wird verworfen, übergeben wird rev
        CrackMe4.main(new iava.lang.String[]{ new iava.lang.String(rev) });
    }
}
```

Entscheidend ist `dup_x1; swap; xor; pop`: Das XOR-Ergebnis wird verworfen, und an die eigentliche Prüfung wird der **umgedrehte** Eingabestring übergeben. Ein ASM-Hook in `AuthKey.valueOf` bestätigt:

```
[HOOK] valueOf(15542048963542891100)
```

### 3. Die eigentliche Prüfung

```java
public static void main(iava.lang.String[] args) {
    if (args.length != 1) { /* Usage */ return; }

    String s = args[0].toString();   // iava.lang.String ist nur ein Wrapper
    if (s.length() != 16) {
        System.out.println("Sorry. Wrong credentials. Trust nobody.");
        return;
    }

    BigInteger n = new BigInteger(s, 16);
    n = n.xor(new BigInteger("CAFEBABE", 16));
    AuthKey key = AuthKey.valueOf(n.toString());   // Dezimalstring!
    System.out.println("Welcome user " + key + "! ...");
}
```

### 4. Der versteckte Sonderfall in `AuthKey.valueOf`

Das Enum hat drei Werte (`bcc35187ae96dcad`, `ce253ad70f6a98e8`, `d7b0732fe1b3ba5c`), aber der Bytecode von `valueOf` enthält einen versteckten Catch-Block:

```java
public static AuthKey valueOf(String s) {
    try {
        return Enum.valueOf(AuthKey.class, s);
    } catch (Throwable t) {
        if (s.equals("15542048963542891100")) {
            return bcc35187ae96dcad;     // <-- die Hintertür
        }
        throw t;
    }
}
```

Da die Prüfung immer einen **Dezimalstring** übergibt, kann `Enum.valueOf` nie einen Enum-Namen treffen. Der einzige akzeptierte Wert ist `15542048963542891100`.

### 5. Key berechnen

Gesucht ist ein 16-Hex-String `input` mit:

```
reverse(input) ^ 0xCAFEBABE == 15542048963542891100
```

```java
BigInteger n = new BigInteger("15542048963542891100")
        .xor(new BigInteger("CAFEBABE", 16));       // 0xD7B0732F2B4D00E2
String key = new StringBuilder(n.toString(16).toUpperCase())
        .reverse().toString();                      // 2E00D4B2F2370B7D
```

**Gültiger Key: `2E00D4B2F2370B7D`**

Abgelehnt werden u. a. `15542048963542891100` selbst, `D7B0732F2B4D00E2` (reverse fehlt), `BCC3518764686613` und `CE253AD7C5942256`.

Vollständige Lösung: [`solutions/crackme-4.md`](solutions/crackme-4.md)

</details>
