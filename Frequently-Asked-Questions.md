### What is js2pets?

**js2pets** is an extension of the [jsonschema2pojo](https://github.com/joelittlejohn/jsonschema2pojo) project. It introduces custom rules to give users greater flexibility when generating Java POJOs (Plain Old Java Objects) from JSON schemas.

### How does js2pets differ from jsonschema2pojo?

While **jsonschema2pojo** is an excellent tool for converting JSON schemas into Java classes, **js2pets** allows you to go further by providing additional custom rule configurations. You can fine-tune the generation of your Java classes by controlling constructor generation, and apply additional rules that **jsonschema2pojo** doesn’t natively support.

### What custom rules can I define with js2pets?

With **js2pets**, you can create custom rules to control various aspects of POJO generation, such as:
- Constructor behavior (e.g., excluding no-arg constructors).
- Custom annotations or specific Java class structures. This allows you to customize the output to better match your project’s requirements.

### How do I integrate js2pets into my project?

Integration is straightforward. **js2pets** supports both Maven and Gradle. You can add it as a dependency to the **jsonschema2pojo** plugin in your build configuration (`pom.xml` or `build.gradle.kts`) and define your custom rules directly.

### What are the core dependencies of js2pets?

Besides **jsonschema2pojo**, the core dependencies are:
- **Apache Commons Lang3**: Used for string utilities and helper methods.
- **Apache Commons Collections4**: Provides extended collection utilities and optimizations.

### Is js2pets compatible with IDEs like IntelliJ IDEA or Eclipse?

Yes, **js2pets** works seamlessly with popular IDEs. As long as your IDE supports Maven or Gradle projects, **js2pets** will integrate without issue, maintaining features like IntelliSense and classpath management.

### Can I use js2pets with both Maven and Gradle?

Absolutely! The project is designed to be compatible with both build systems. Configuration is slightly different depending on the system you use, but both Maven and Gradle are fully supported.

### How can I contribute to js2pets?

Contributions are encouraged! Whether it's submitting bug reports, feature suggestions, or improving documentation, you're welcome to participate. For details on how to contribute, please refer to our [contribution guidelines](https://github.com/lengors/js2pets/blob/main/CONTRIBUTING.md).

If you have more questions, feel free to [open an issue](https://github.com/lengors/js2pets/issues) on the repository or start a discussion in our [GitHub Discussions](https://github.com/lengors/js2pets/discussions).