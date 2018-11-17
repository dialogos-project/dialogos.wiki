[(this page in German)](https://github.com/dialogos-project/dialogos/wiki/Grammatiken)

DialogOS speech recognizer nodes use grammars for restricting the possible utterances that the recognizer should consider. This greatly improves recognition accuracy, as long as the user sticks to the utterances that the grammar permits.

There are multiple ways in which you can specify the grammar:

## Using the DirectGrammar

If you select "DirectGrammar" entry under "Grammar" in the recognizer node, DialogOS automatically constructs a grammar which recognizes exactly the keywords you specify in the list below. The node will have as many output ports as it has possible recognition outcomes.

For example, you may specify two lines, "yes" and "no" and the recognizer will map whatever you say to these two possibilities. The node will have two ports, one for each recognition outcome.

You may also add a time-out port (see "Options" tab) that is triggered if recognition is not successful within the predetermined time. Grammars will map _anything_ you say to the recognition outcomes. E.g., if you say "maybe" in the example above, it may well be recognized as yes _or_ no. Set a lower threshold ("Options") to reject hypotheses if they are not good matches to the defined recognition outcomes. Select "enable garbage" to enable recognition even if the user speaks words that are not part of the template (i.e., template: "I want pizza", user: "I want a large pizza").

## Using a pre-defined grammar

If thvee abo is too constraining, you can alternatively specify a grammar for the recognizer. You manage the grammars your dialogue knows about under the Graph -> Grammars menu.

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

## Using a DynamicGrammar

Use dynamic grammar to compute a grammar from a DialogOS script expression. For example, you could define the options to be recognized based on other variables. 

### Known issues with the PocketSphinx plugin

Observe that grammars for use with PocketSphinx need to satisfy the following criteria:
* The grammar must declare a start symbol, using the `root` keyword.
* There must be at least one rule for the start symbol that is `public`.

Furthermore, there is the limitation (see issue [#22](../issues/22)) that PocketSphinx attempts to read the grammar using the platform's default character encoding. At the same time, the Java part of DialogOS seems to generally encode the grammar in UTF-8. This can lead to a mismatch, especially under Windows, where the default encoding is ISO-8859-1 for Western languages. See the issue for workarounds.

## Pattern matching

In theory, one should be able to return semantic representations from the grammar ("tags") and match them against the patterns specified in the recognizer node. We currently don't quite understand how to do this.
