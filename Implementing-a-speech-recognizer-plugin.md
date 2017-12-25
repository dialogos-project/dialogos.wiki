# Implementing a speech recognizer plugin

A speech recognizer plugin in DialogOS consists of three components:
* The _recognizer interface_, which implements `com.clt.speech.recognition.Recognizer`.
* The _recognizer client_, which extends `com.clt.dialog.client.RecognizerClient`.
* The _recognizer plugin_, which implements `com.clt.dialogos.plugin.Plugin`.

The recognizer interface and client are packaged together in a single Gradle module. The recognizer plugin is packaged into a separate Gradle module, below the `plugins` directory. Both modules should be included in `settings.gradle`.

## Interface and client

## Plugin

Ensure that there is a file `src/main/resources/META-INF/services/com.clt.dialogos.plugin.Plugin`, and that it contains the fully qualified name of the recognizer plugin class in a single line.

Ensure that the plugin is registered as a recognizer plugin, by having the following line in the `initialize` method of your plugin class (where `MyNode` is your plugin node class, i.e. a subclass of `com.clt.diamant.graph.Node`):

```
com.clt.diamant.graph.Node.registerNodeTypes("Speech Recognition", Arrays.asList(new Class<?>[]{MyNode.class}));
```

If you want an icon displayed next to "Speech Recognition" in the node palette on the right-hand side, ensure that:
* The package mentioned in `Resources#resources` matches the package of your plugin.
* There is a file `src/main/resources/<your package>/<MyNode>.png`, where `<MyNode>` stands for your plugin node class.
