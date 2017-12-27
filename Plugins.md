
## DialogOS plugins

DialogOS has a plugin architecture based on [Java services](https://docs.oracle.com/javase/8/docs/api/java/util/ServiceLoader.html), which it uses e.g. to talk to ASR and TTS libraries and the Lego interface. Plugins need to provide the `com.clt.dialogos.plugin.Plugin` service.

For the service loader to find a plugin…
- it needs to be in the classpath
- it needs a `META-INF/services/com.clt.dialogos.plugin.Plugin` file that contains the fully qualified name of the plugin class implementing the `com.clt.dialogos.plugin.Plugin` interface, e.g. `com.example.MyPlugin`.

See [`plugins/exampleplugin`](https://gogs.mafiasi.de/05koehn/dialogos/src/master/plugins/exampleplugin) for a minimal plugin implementation.