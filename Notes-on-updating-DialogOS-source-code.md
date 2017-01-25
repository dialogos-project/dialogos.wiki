* Many build-files refer to libraries in the `JavaLibs` directory. This directory is now called `libs`.
* The module `Dialog_ClientInterface` is now called `ClientInterface`.
* In Java 8, the Java Apple Extensions are deprecated. However, the necessary library is still available in `libs`, so everything still compiles (and works correctly).
* In Java 8, classes can no longer simultaneously inherit from `List` and `Set`. I edited `UniqueList` in `com.clt.base` to only implement `List`; this seems to be fine for the rest of the code.
