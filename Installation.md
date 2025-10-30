[![Maven Central](https://img.shields.io/maven-central/v/de.bsommerfeld.pathetic/api.svg?label=Maven%20Central)](https://central.sonatype.com/search?q=de.bsommerfeld.pathetic)

We recommend using a build tool to add Pathetic to your project. This guide provides instructions for Maven and Gradle.
Pathetic is now officially published to Maven Central (since version `5.4.0`).

---

## Maven

Add the dependencies directly to your `pom.xml`. No additional repositories are required — Maven Central is included by default.

```maven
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

Add the dependencies to your module's `build.gradle` (Groovy DSL):

```gradle
dependencies {
    implementation 'de.bsommerfeld.pathetic:engine:5.4.0'
    implementation 'de.bsommerfeld.pathetic:api:5.4.0'
}
```

Or with Kotlin DSL (`build.gradle.kts`):

```kotlin
dependencies {
    implementation("de.bsommerfeld.pathetic:engine:5.4.0")
    implementation("de.bsommerfeld.pathetic:api:5.4.0")
}
```

> [!TIP]
> Use `5.4.0` or check [Maven Central](https://central.sonatype.com/search?q=de.bsommerfeld.pathetic) for the latest version.