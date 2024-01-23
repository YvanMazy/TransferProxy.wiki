# Overview
Plugins are jar files that you place in the `plugins` folder. They are automatically started when the server starts. Overall, it is thanks to this that you will be able to configure the redirection rules and configure the proxy that you wish.

Here are some possibilities you can do with plugins:
- Configure redirection rules, determine which server to send the player to.
- Configure what to display on the MOTD when the server is pinged.
- Block connections based on certain factors you decide.
- And pretty much anything that happens when the player logs in.

A demo plugin using Gradle is available [**HERE**](https://github.com/Darkkraft/TransferProxy-Demo-plugin).

# Gradle/Maven Dependency

If you want to import TransferProxy API as a dependency for gradle or maven, here is how to do it:

## Gradle
Repository:
```gradle
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}
```
Dependency:
```gradle
compileOnly 'com.github.Darkkraft.TransferProxy:api:<VERSION>'
```
## Maven
Repository:
```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>
```
Dependency:
```xml
<dependency>
    <groupId>com.github.Darkkraft.TransferProxy</groupId>
    <artifactId>api</artifactId>
    <version><VERSION></version>
</dependency>
```

It is also possible to import TransferProxy with these implementations by replacing `api` with `core`.
Replace <VERSION> with the version you are using.

The latest version is: ![Release](https://jitpack.io/v/Darkkraft/TransferProxy.svg)

# How to develop a plugin?

The first step is to create a `plugin.yml` file in your project's resource files. The plugin.yml must respect the following format:

```yml
name: DemoPlugin
author: Darkkraft
version: 1.0
description: This is a demo plugin.
main: be.darkkraft.demoplugin.DemoPlugin
```

Then create the main class, indicate in the plugin.yml. This class must implements `be.darkkraft.transferproxy.api.plugin.Plugin`.
Here is an example of a main class:
```java
public final class DemoPlugin implements Plugin {

    @Override
    public void onEnable() {
    }

    @Override
    public void onDisable() {
    }

}
```

Now you can configure the `LoginHandler` which allows you to manage transfer rules or the `StatusHandler` which allows you to manage MOTD for example.
```java
this.getProxy().getModuleManager().<ReadyListener>setListener(EventType.READY, connection -> connection.transfer("lobby.my-server.com", 25565));
```
_This code automatically sends all players to the `lobby.my-server.com` server._