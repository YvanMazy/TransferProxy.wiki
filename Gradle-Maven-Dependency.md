If you want to import TransferProxy API as a dependency for gradle or maven, here is how to do it:

## Gradle:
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
## Maven:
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