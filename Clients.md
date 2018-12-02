This page explains how to implement a client for DialogOS.

[Javadoc](https://jitpack.io/com/github/dialogos-project/dialogos/dialogos/-SNAPSHOT/javadoc/com/clt/dialog/client/Client.html) that explains the methods of the Client class.

You will need to make the classes of the DialogOS client interface available to your client at compile time. For now, download the [dialogos-client Jar file](https://github.com/dialogos-project/dialogos/releases/download/2.0.3/dialogos-client-2.0.3.jar) from Github. In a later release, we will make current versions of the client library available on Jitpack (see [#127](https://github.com/dialogos-project/dialogos/issues/127)).


## Example clients

* [Echo client](https://github.com/dialogos-project/dialogos-echo-client): Extremely simple client that simply sends each message that it receives back to DialogOS.
* [Demo client](https://github.com/dialogos-project/dialogos-demo-client): Client that turns a lightbulb on and off in a GUI simulation.
* [Jython client](https://github.com/dialogos-project/jython-demo-client): Illustrates how to implement a client in [Jython](http://www.jython.org/).

