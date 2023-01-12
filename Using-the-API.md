[![](https://jitpack.io/v/Skjolberg/SimpleBlockRegenAPI.svg)](https://jitpack.io/#Skjolberg/SimpleBlockRegenAPI)

You can find the latest version of the SBR API by [clicking here](https://github.com/Skjolberg/SimpleBlockRegenAPI)

## How to include the API:
Maven:
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.Skjolberg</groupId>
        <artifactId>SimpleBlockRegenAPI</artifactId>
        <version>{version}</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```
Gradle (groovy):
```groovy
repositories {
    maven { url 'https://jitpack.io' }
}
dependencies {
    compileOnly "com.github.Skjolberg:SimpleBlockRegenAPI:{version}"
}
```
Gradle (kotlin):
```kotlin
repositories {
    maven("https://jitpack.io")
}
dependencies {
    compileOnly("com.github.Skjolberg:SimpleBlockRegenAPI:{version}")
}
```

