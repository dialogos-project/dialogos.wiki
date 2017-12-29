# Using grammars

DialogOS speech recognizer nodes can use grammars for restricting the possible utterances that the recognizer should consider. This greatly improves recognition accuracy, as long as the user sticks to the utterances the grammar permits.

There are two main ways in which you can specify the grammar.

## Using the DirectGrammar

If you select "DirectGrammar" entry under "Grammar" in the recognizer node, DialogOS automatically constructs a grammar which can recognize exactly the keywords you specified below.

## Using your own grammar

If this is too constraining for you, you can alternatively specify a grammar for the recognizer. You can manage the grammars your dialogue knows about under the Graph -> Grammars menu.

Grammars in DialogOS are written in the Speech Recognition Grammar Format (SRGF), which is documented [here](https://www.w3.org/TR/speech-grammar/). That page also has a number of examples which you can try out. Note that the SRGF grammars you use in DialogOS _must_ declare a start symbol, using the "root" command.

## Pattern matching

In theory, one should be able to return semantic representations from the grammar ("tags") and match them against the patterns specified in the recognizer node. We currently don't quite understand how to do this (see issue #20).
