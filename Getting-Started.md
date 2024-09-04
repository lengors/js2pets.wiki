This guide will help you set up and use the **js2pets** library in your projects, enhancing the capabilities of the [jsonschema2pojo](https://github.com/joelittlejohn/jsonschema2pojo) tool.

## Prerequisites

- **Java Development Kit (JDK)**: Ensure you have JDK 8 or later installed.
- **Build Tool**: You can use either Maven or Gradle, depending on your project setup.

## Setting Up js2pets

To integrate **js2pets** into your project, follow these steps:

### Maven Setup

Include **js2pets** as a dependency in your Maven project's `pom.xml` file under the **jsonschema2pojo** plugin:

```xml
<plugin>
  <groupId>org.jsonschema2pojo</groupId>
  <artifactId>jsonschema2pojo-maven-plugin</artifactId>
  <version>${jsonschema2pojo.version}</version>
  <configuration>
    <includeConstructors>true</includeConstructors>
    <includeNoArgsConstructor>false</includeNoArgsConstructor>
    <customRuleFactory>io.github.lengors.js2pets.factories.EnhancedRuleFactory</customRuleFactory>
  </configuration>
  <executions>
    <execution>
      <id>generate-pojos</id>
      <goals>
        <goal>generate</goal>
      </goals>
    </execution>
  </executions>
  <dependencies>
    <dependency>
      <groupId>io.github.lengors</groupId>
      <artifactId>js2pets</artifactId>
      <version>${js2pets.version}</version>
    </dependency>
  </dependencies>
</plugin>
```

Make sure to replace `${js2pets.version}` with the latest version of **js2pets** available.

### Gradle Setup

To use **js2pets** with Gradle, configure your `build.gradle.kts` file as follows:

```kotlin
plugins {
    id("org.jsonschema2pojo") version jsonschema2pojoVersion
}

buildscript {
    repositories {
        mavenLocal()
    }

    dependencies {
        classpath("io.github.lengors:js2pets:$js2petsVersion")
    }
}

jsonSchema2Pojo {
    setCustomRuleFactory(EnhancedRuleFactory.IncludeNoArgsConstructor::class.java)
    includeConstructors = true
}
```

Again, replace `$js2petsVersion` with the latest version of **js2pets**.

### Building Your Project

Once you’ve added **js2pets** to your project, build it to ensure everything is set up correctly:

#### Maven Build

```bash
mvn clean install
```

#### Gradle Build

```bash
./gradlew build
```

These commands will compile your project, install dependencies, and ensure **js2pets** is integrated properly.

### Using js2pets

After configuring **js2pets**, it will automatically enhance the JSON schema to Java POJO conversion process in your project. Customize your JSON schema, and **jsonschema2pojo** will generate Java classes that include constructors based on the rules defined in **js2pets**.

## Example Configurations

### Custom Rule Factory with No-Args Constructor Excluded

Here’s an example configuration that uses a custom rule factory and excludes the no-args constructor:

```xml
<configuration>
  <includeConstructors>true</includeConstructors>
  <includeNoArgsConstructor>false</includeNoArgsConstructor>
  <customRuleFactory>io.github.lengors.js2pets.factories.EnhancedRuleFactory</customRuleFactory>
</configuration>
```

### Minimal Configuration

For a minimal setup, you might only specify the custom rule factory:

```xml
<configuration>
  <includeConstructors>true</includeConstructors>
  <customRuleFactory>io.github.lengors.js2pets.factories.EnhancedRuleFactory</customRuleFactory>
</configuration>
```

## Troubleshooting

If you encounter any issues while using **js2pets**, check out the [Troubleshooting](./Troubleshooting) page for common problems and their solutions.

For detailed API documentation, visit the [Javadoc](https://javadoc.io/doc/io.github.lengors/js2pets) page.