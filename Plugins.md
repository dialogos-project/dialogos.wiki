
## DialogOS plugins

DialogOS has a plugin architecture based on [Java services](https://docs.oracle.com/javase/8/docs/api/java/util/ServiceLoader.html), which it uses e.g. to talk to the Lego interface or databases and also uses for the built-in ASR and TTS. Plugins need to provide the `com.clt.dialogos.plugin.Plugin` service.

For the service loader to find a plugin…
- it needs to be in the classpath
- it needs a `META-INF/services/com.clt.dialogos.plugin.Plugin` file that contains the fully qualified name of the plugin class implementing the `com.clt.dialogos.plugin.Plugin` interface, e.g. `com.example.MyPlugin`.

See the plugin [`dialogos-plugin-minimalio`](https://github.com/dialogos-project/dialogos-plugin-minimalio) for a minimal plugin implementation. 

For dependency management in your plugin repository, we propose that you make use of the jitpack.io service: add ```maven { url "https://jitpack.io" }``` to your repositories and add ```compile 'com.github.dialogos-project:dialogos:jitpack-SNAPSHOT'``` as dependency. For an example, please see e.g. https://github.com/dialogos-project/dialogos-sqlite-plugin/ and its [build.gradle](https://github.com/dialogos-project/dialogos-sqlite-plugin/blob/master/build.gradle). Using this method, you can simply call `gradle run` to test your plugin in the full context of DialogOS.