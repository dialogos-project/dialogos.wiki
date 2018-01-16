# Using grammars

DialogOS speech recognizer nodes can use grammars for restricting the possible utterances that the recognizer should consider. This greatly improves recognition accuracy, as long as the user sticks to the utterances the grammar permits.

There are two main ways in which you can specify the grammar.

## Using the DirectGrammar

If you select "DirectGrammar" entry under "Grammar" in the recognizer node, DialogOS automatically constructs a grammar which can recognize exactly the keywords you specified below.

## Using your own grammar

If this is too constraining for you, you can alternatively specify a grammar for the recognizer. You can manage the grammars your dialogue knows about under the Graph -> Grammars menu.

Grammars in DialogOS are written in the Speech Recognition Grammar Format (SRGF). The DialogOS-specific dialect is described [here](https://dialogossose17.github.io/tutorials/grammatiken.html). Note that the standard PocketSphinx model for German does not support digits literally; you have to write the grammar as follows:

```
language "Deutsch";
root $zahl;
public $zahl = $ziffer { $ = parseInt($ziffer); };
$ziffer = "null" { $ = "0" } 
        | "eins" { $ = "1" } 
        | "zwei" { $ = "2" }
        | "drei" { $ = "3" }
        | "vier" { $ = "4" }
        | "fünf" { $ = "5" }
        | "sechs" { $ = "6" }
        | "sieben" { $ = "7" }
        | "acht" { $ = "8" }
        | "neun" { $ = "9" } ;
```

### Known issues with the PocketSphinx plugin

Observe that grammars for use with PocketSphinx need to satisfy the following criteria:
* The grammar must declare a start symbol, using the `root` keyword.
* There must be at least one rule for the start symbol that is `public`.

Furthermore, there is the limitation (see issue [#22](../issues/22)) that PocketSphinx attempts to read the grammar using the platform's default character encoding. At the same time, the Java part of DialogOS seems to generally encode the grammar in UTF-8. This can lead to a mismatch, especially under Windows, where the default encoding is ISO-8859-1 for Western languages. See the issue for workarounds.

## Pattern matching

In theory, one should be able to return semantic representations from the grammar ("tags") and match them against the patterns specified in the recognizer node. We currently don't quite understand how to do this (see issue #20).
