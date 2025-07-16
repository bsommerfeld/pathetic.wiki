We recommend using a build tool to add Pathetic to your project. This guide provides instructions for **Maven** and **Gradle**.

Pathetic is currently hosted on **JitPack**, with future support for Maven Central planned.

---

## Maven

First, add the JitPack repository to your `pom.xml` if you haven't already:

```maven
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Next, add the Pathetic dependencies. **Note:** Remember to replace `VERSION` with the latest release tag.

```maven
<dependencies>
    <dependency>
        <groupId>com.github.bsommerfeld.pathetic</groupId>
        <artifactId>engine</artifactId>
        <version>VERSION</version>
    </dependency>

    <dependency>
        <groupId>com.github.bsommerfeld.pathetic</groupId>
        <artifactId>api</artifactId>
        <version>VERSION</version>
    </dependency>
</dependencies>
```

---

## Gradle

Add the JitPack reppository to your root `build.gradle` file:

```gradle
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}
```

Then, add the dependencies to your module's `build.gradle` file. **Note:** Remember to replace `VERSION` with the latest release tag.

```gradle

dependencies {
    implementation 'com.github.bsommerfeld.pathetic:engine:VERSION'
    implementation 'com.github.bsommerfeld.pathetic:api:VERSION'
}
```