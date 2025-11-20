[![Maven Central](https://img.shields.io/maven-central/v/de.bsommerfeld.pathetic/api.svg?label=Maven%20Central)](https://central.sonatype.com/search?q=de.bsommerfeld.pathetic)

If you are still manually dragging JAR files into your project folder in 2025, this library can't save you. For civilized developers, Pathetic is available on **Maven Central**.

No custom repositories required. Just plug it in.

---

## Maven

XML is pain, but at least the integration is simple.

```xml
<dependencies>
    <dependency>
        <groupId>de.bsommerfeld.pathetic</groupId>
        <artifactId>engine</artifactId>
        <version>5.4.0</version>
    </dependency>
    <dependency>
        <groupId>de.bsommerfeld.pathetic</groupId>
        <artifactId>api</artifactId>
        <version>5.4.0</version>
    </dependency>
</dependencies>
```

---

## Gradle

For the cool kids.

**Groovy DSL:**

```gradle
dependencies {
    implementation 'de.bsommerfeld.pathetic:engine:5.4.0'
    implementation 'de.bsommerfeld.pathetic:api:5.4.0'
}
```

**Kotlin DSL:**

```kotlin
dependencies {
    implementation("de.bsommerfeld.pathetic:engine:5.4.0")
    implementation("de.bsommerfeld.pathetic:api:5.4.0")
}
```

> [!IMPORTANT]
> Check the badge above for the latest version. We fix things faster than you can report them.