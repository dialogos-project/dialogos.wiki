# Implementing a speech recognizer plugin

A speech recognizer plugin in DialogOS consists of three components:
* The _recognizer interface_, which implements `com.clt.speech.recognition.Recognizer`.
* The _recognizer client_, which extends `com.clt.dialog.client.RecognizerClient`.
* The _recognizer plugin_, which implements `com.clt.dialogos.plugin.Plugin`.

It is convenient to package all three components into a single Gradle project. These projects can either be standalone, or subprojects of the dialogos gradle projects. The Sphinx and MaryTTS plugins put the client classes into a "client" subpackage and the plugin classes into a "plugin" subpackage. Other plugins should follow this convention. 

A standalone Grad project needs to include a dependency to DialogOS, preferrably via jitpack.io. See [plugins](plugins).
A Gradle subproject needs to be included in the top-level `settings.gradle`. The `build.gradle` for the subproject needs to declare dependencies on `:Diamant`, `:com.clt.speech`, and `:RecognizerClient`, plus any other dependencies that are required to run your speech recognizer.

## Interface and client

The most important method in the recognizer interface is `startImpl`, which does whatever your speech recognizer needs to do to recognize speech, and then returns an object of type `com.clt.speech.recognition.RecognitionResult`. `RecognitionResult` is an interface; thus, you will need to implement your own class for it. Alternatively, if your recognizer returns the recognition result as a single string, and you do not care about confidences, you can use the class `com.clt.speech.recognition.simpleresult.SimpleRecognizerResult` in the `com.clt.speech` subproject.

The recognizer client implements the method `createRecognizer`, which returns an instance of your recognizer interface. It also defines a bunch of other methods which provide metadata.

## Plugin

A key class in your plugin is the plugin node class. This is a subclass of `com.clt.diamant.graph.Node` which defines the behavior of the nodes in the DialogOS graph which call your plugin. We write `MyNode` for your node class below; replace it as appropriate. You simplify your life considerably if you subclass `com.clt.diamant.graph.nodes.AbstractInputNode`.

Ensure that there is a file `src/main/resources/META-INF/services/com.clt.dialogos.plugin.Plugin`, and that it contains the fully qualified name of the recognizer plugin class in a single line.

Ensure that the plugin is registered as a recognizer plugin, by having the following line in the `initialize` method of your plugin class:

```
com.clt.diamant.graph.Node.registerNodeTypes("Speech Recognition", Arrays.asList(new Class<?>[] { MyNode.class } ));
```

Set the name under which the configuration panel your plugin is displayed in the "Graph" menu by returning it from the `getName` method of your plugin class.

### Node Toolbox

The node toolbox is the rightmost part of the DialogOS window, which displays the palette of node types. You define the name under which your plugin will be displayed in the toolbox by returning it from the `getNodeTypeName` method of your node class.

If you want an icon displayed next to the name, ensure that:
* The package mentioned in `Resources#resources` matches the package of your plugin.
* There is a file `src/main/resources/<your package>/<MyNode>.png`, where `<MyNode>` stands for your node class.

