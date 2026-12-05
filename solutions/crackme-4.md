# Lösung für CrackMe #4 – mein Reverse-Engineering

<details>
<summary>Spoiler-Warnung</summary>

## 1. Überblick

Die JAR ist klein (drei Klassen) und mit Threadtear deobfuskiert worden (`Deobfuscated-By: Threadtear (dev)` im Manifest). Sie läuft unter JDK 8 ohne Probleme:

```
$ java -jar "CrackMe #4.jar" 2E00D4B2F2370B7D
Welcome user bcc35187ae96dcad! You were successfully logged in!
Tell me if you liked it at twitter: @graxcoding
```

Die Klassen:

- `me/nov/crackme/CrackMe4` – zwei `main`-Methoden (eine echte, eine Bridge/Synthetic)
- `me/nov/crackme/AuthKey` – ein Enum mit drei Werten
- `iava/lang/String` – eine gefälschte String-Klasse (fauler Trick, s. u.)

## 2. Der Trick mit den zwei `main`-Methoden

CFR verwechselt die beiden Methoden; der Bytecode klärt es:

```java
// JVM-Einstieg: main(java.lang.String[])
public static void main(java.lang.String[] args) {
    if (args.length > 0) {
        BigInteger x  = new BigInteger(args[0], 16);                        // original
        BigInteger rev = new BigInteger(
            new StringBuilder(args[0]).reverse().toString(), 16);          // umgedreht

        // Bytecode: x, rev, dup_x1, swap, xor, pop
        // -> xor wird verworfen, übergeben wird rev
        String passed = ... ; // reverse(args[0])
        CrackMe4.main(new iava.lang.String[]{ new iava.lang.String(passed) });
    }
}
```

Entscheidend ist die Sequenz `dup_x1; swap; xor; pop`: Das Ergebnis von `xor` wird verworfen, und an die eigentliche Prüfmethode wird der **umgedrehte** Eingabestring übergeben. Ich habe das mit einem ASM-Hook in `AuthKey.valueOf` verifiziert:

```
[HOOK] valueOf(15542048963542891100)
```

## 3. Die eigentliche Prüfung

```java
// echte main(iava.lang.String[])
public static void main(iava.lang.String[] args) {
    if (args.length != 1) { /* Usage */ return; }

    // iava.lang.String ist nur ein Wrapper mit length()/charAt()
    String s = args[0].toString();
    if (s.length() != 16) {
        System.out.println("Sorry. Wrong credentials. Trust nobody.");
        return;
    }

    BigInteger n = new BigInteger(s, 16);
    n = n.xor(new BigInteger("CAFEBABE", 16));
    AuthKey key = AuthKey.valueOf(n.toString());   // wirft bei unbekanntem Wert
    System.out.println("Welcome user " + key + "! ...");
}
```

Die Länge muss also genau 16 Hex-Zeichen betragen.

## 4. Der versteckte Sonderfall in `AuthKey.valueOf`

Das Enum hat drei Werte:

```java
enum AuthKey {
    bcc35187ae96dcad,
    ce253ad70f6a98e8,
    d7b0732fe1b3ba5c;
}
```

Der Bytecode von `valueOf` hat aber einen versteckten Catch-Block:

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

Da die Prüfung immer `n.toString()` (einen **Dezimalstring**) übergibt, kann `Enum.valueOf` nie einen der Enum-Namen treffen. Der einzige akzeptierte Wert ist daher `15542048963542891100`.

## 5. Key berechnen

Gesucht ist ein 16-Hex-String `input`, für den gilt:

```
reverse(input) ^ 0xCAFEBABE == 15542048963542891100
```

Also:

```python
n   = 15542048963542891100 ^ 0xCAFEBABE   # = 0xD7B0732F2B4D00E2
rev = f"{n:016X}"                          # D7B0732F2B4D00E2
input = rev[::-1]                          # 2E00D4B2F2370B7D
```

**Gültiger Key: `2E00D4B2F2370B7D`**

Kurz in Java:

```java
BigInteger n = new BigInteger("15542048963542891100")
        .xor(new BigInteger("CAFEBABE", 16));
String key = new StringBuilder(n.toString(16).toUpperCase()).reverse().toString();
System.out.println(key);   // 2E00D4B2F2370B7D
```

## 6. Verifikation

```
$ java -jar "CrackMe #4.jar" 2E00D4B2F2370B7D
Welcome user bcc35187ae96dcad! You were successfully logged in!
Tell me if you liked it at twitter: @graxcoding
```

Abgelehnt werden u. a. `15542048963542891100` selbst (keine 16 Hex-Zeichen),
`D7B0732F2B4D00E2` (reverse fehlt), `BCC3518764686613`, `CE253AD7C5942256`
und alle Varianten, bei denen der XOR-Wert nicht genau `15542048963542891100` ergibt.

## 7. Bonus: Was die Enum-Namen angeht

Die drei Enum-Namen sind Hex-Zahlen, aber `valueOf` bekommt nie einen Namen zu sehen – die Decimal-Konvertierung in der Prüfung macht das unmöglich. Sie sind reine Ablenkung; nur der eingebaute Sonderfall zählt.

</details>
