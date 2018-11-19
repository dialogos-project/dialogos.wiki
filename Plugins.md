You can extend DialogOS with new node types by implementing _plugins_. This document describes how to do this.

## Implementing the plugin

A plugin is a Java class that implements the interface `com.clt.dialogos.plugin.Plugin`. Its main function is to register a bunch of node types with DialogOS.

Nodes are Java classes that are derived from the base class `com.clt.diamant.graph.Node`. Of particular note are the methods `execute`, which is called by DialogOS every time the node becomes active in the dialog, and `createEditorComponent`, which returns a Swing component that is shown as an additional tab in the node's "properties" window.


## Declaring your plugin to DialogOS

To make your plugin visible to DialogOS, you need to supply a file `META-INF/services/com.clt.dialogos.plugin.Plugin`. This file needs to contain the fully qualified name of your plugin class, e.g. `com.example.MyPlugin`.

The easiest way to bundle such a file with your plugin is to put it in `src/main/resources/META-INF/services/com.clt.dialogos.plugin.Plugin` and use your build tool (e.g. Gradle or Maven) to create a Jar file with all your classes and resources. This should put the file in the right place inside the Jar file.


## Running your plugin during development

While you develop your plugin, the easiest way to test it is to set `mainClassName = 'com.clt.dialogos.DialogOS'` in your `build.gradle` file. Then you can run `./gradlew run` to start DialogOS with your plugin loaded. Notice that this run of DialogOS will contain only your own plugin and the standard plugins (speech recognizer & synthesis), and you will only have access to the English speech recognizer and synthesizer.


## Deploying your plugin

If you run DialogOS in some other way, your plugin and all of its dependencies need to be on the classpath.

To deploy a plugin into an existing DialogOS installation (from an official DialogOS release), proceed as follows.
1. Find the directory into which the installer installed DialogOS. On MacOS, this is `/Applications/DialogOS`.
2. Within this directory, find the `plugins` subdirectory.
3. Copy the Jar file for your plugin, along with all the Jar files for the dependencies (except for DialogOS itself), into the `plugins` directory.

When you next start DialogOS, you should see that your plugin is being loaded on the startup screen, and the nodes from your plugin should be available.

## Examples

See the plugin [`dialogos-plugin-minimalio`](https://github.com/dialogos-project/dialogos-plugin-minimalio) for a minimal plugin implementation.

If you would like to implement a DialogOS plugin in Python, see https://github.com/dialogos-project/jython-plugin

