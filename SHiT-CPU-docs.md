Mini-CPU
========

:::info
### Notation
- $32 (Dollar + zwei Zeichen) beschreibt einen hexadezimalen Wert
:::

## Allgemeines
- 8 bit address space ("Pointer" sind 8 bit groß)
- Speicher ist 256 Bytes groß 
- CPU startet Ausführung an $00 (von dort wird dir erste Instruction geladen)
- CPU Register (Speicher-slots direkt in der CPU, sind je 8 Bit groß)
    - ACC: Der Akkumulator. Wird für fast alles verwendet. Beim Start hat dieser den Wert $00.
    - PC (program counter): zeigt immer auf die Instruktion, die als nächstes ausgeführt wird (am Anfang ist PC also $00)


## Instruction Set

Instructions haben eine variable Länge von 1 bis 3 bytes. Wie lang die Instruction ist, entscheidet das erste Byte (genannt *Opcode*). Der Opcode bestimmt auch, um welche Instruction es sich handelt. Alle weiteren Bytes sind nur Argumente.

Die Notation `[var]` bedeutet, dass `var` nur als Pointer in dem Speicher benutzt wird. Wichtig ist also das Byte an der Speicheradresse `var`, nicht `var` selber. Im Gegensatz dazu bedeutet die Notation `#v`, dass `v` direkt als Wert benutzt wird (ein sog. *immediate*).

| Opcode | Mnemonic | Länge | Beschreibung |
| ------ | -------- | ----- | ------------ |
| $00 | `nop` | 1 | (*no operation*) Tut gar nichts. |
| | | |
| $10 | `ld [src]` | 2 | (*load*) Lädt den Wert an der Speicheradresse `src` in ACC |
| $11 | `ldi #v` | 2 | (*load immediate*) Schreibt den Wert `v` in den Akkumulator |
| $12 | `st [dst]` | 2 | (*store*) Schreibt den Wert von ACC an die Speicheradresse `dst` |
| $13 | `sti #v [dst]` | 3 | (*store immediate*) Schreibt den Wert `v` an die Speicheradresse `dst` |
| $14 | `mov [src] [dst]` | 3 | (*move*) Kopiert den Wert von der Speicheradresse `src` an die Speicheradresse `dst` (`[src]` wird nicht verändert) |
| | | |
| $20 | `jmp #target` | 2 | (*jump*) Springt an die Adresse `target` (d.h. PC = `target`) |
| $21 | `jz #target` | 2 | (*jump zero*) Springt an die Adresse `target`, *falls* ACC == 0. Sonst tut es nichts. |
| | | |
| $30 | `add [src]` | 2 | (*add*) Addiert den Wert an Adresse `src` auf den Akkumulator auf |
| $31 | `addi #v` | 2 | (*add immediate*) Addiret den Wert `v` auf den Akkumulator auf |
| $32 | `sub [src]` | 2 | (*subtract*) Subtrahiert den Wert von Adresse `src` vom Akkumulator |
| $33 | `subi #v` | 2 | (*subtract immediate*) Subtrahiert den Wert `v` vom Akkumulator |
| $34 | `shr` | 1 | (*shift right*) Shifted den Wert in ACC um ein Bit nach rechts (von links wird eine 0 eingeschoben) |
| $35 | `shl` | 1 | (*shift left*) Shifted den Wert in ACC um ein Bit nach links (von rechts wird eine 0 eingeschoben) |
| $36 | `and [src]` | 2 | (*and*) Führt ein logisches-Und mit ACC und dem Wert an der Adresse `src` durch und speichert das Ergebnis wieder in ACC |
| $37 | `andi #v` | 2 | (*and immediate*) Führt ein logisches-Und mit ACC und dem Wert `v` durch und speichert das Ergebnis wieder in ACC |
| | | |
| $40 | `print [src]` | 2 | (*print*) Interpretiert die Speicherstelle `[src]` als Anfang eines ASCII-Strings und druckt diesen aus. Der String hat folgenden Aufbau: An `[src]` direkt ist die Länge des Strings gespeichert. Danach folgen dann alle Bytes des Strings (also von `src + 1` bis `src + [src]`). Eine "print" instruction ist normalerweise ziemlich ungewöhnlich, aber Instructions ala "kopier die Daten mal an eine Stelle, wo der Nutzer sie sehen kann" gibt es durchaus. |
| | | |
| $50 | `stop` | 1 | (*stop*) Schaltet die Maschine aus/beendet das Programm |


Arithmetische Operatoren funktionieren mit Zweierkomplement-überlauf. `255 + 1 = 0`, `254 + 3 = 1`, `1 - 5 = 252`. Das Ergebnis wird immer im Akkumulator gespeichert.

Falls die CPU eine Instruction ausführen soll, die ungültig ist (also ungültiger Opcode), explodiert die CPU (z.B. einfach `panic!()` :P).

Instructions werden nacheinander ausgeführt. Nachdem eine Instruction ausgeführt wurde, wird der PC entsprechend der Länge der Instruction erhöht. Ausnahme: jump instruction verändern den PC in besonderer Weise.


## Emulator/Program laden

Der Emulator bekommt das Programm über die Kommandozeile gegeben:

```
$ ./my-emu program.bin
```

Die übergebene Datei (hier `program.bin`) muss zwischen 1 und 256 Bytes groß sein. Der Inhalt dieser Datei wird einfach beginnend bei Adresse $00 in den Speicher der Maschine geschrieben. Der Rest des Speichers wird mit $00 initialisiert. 

## Beispiel

Inhalt der 15 Byte großen Datei `simple.bin` (erste Zeile die eigentlichen Daten, dargestellt in hex byte Blöcken, darunter Erklärung):

```
11 09 31 07 12 0c 40 0a 50   05 48 65 6c 6c 6f
\___/ \___/ \___/ \___/ \/   |  |  |  |  |  |
 ldi   addi  st  print exit  5  H  e  l  l  o
```

Die ersten 9 Bytes kodieren die folgenden Instructions:

```
ldi   $60
addi  $01
st    [$0b]
print [$09]
stop
```

Ausgeführt sollte also das passieren:

```
$ ./my-emu simple.bin
Hallo
```