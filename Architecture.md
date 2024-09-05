The **js2pets** project is an extension of **jsonschema2pojo** aimed at enhancing the generation of Java POJOs from JSON schemas, tailored for specific use cases. Below is an overview of the key components and their interactions within the project.

## High-Level Design

### Core Functionality

- **Custom Rule Factory**: The heart of **js2pets** is the custom rule factory (`EnhancedRuleFactory`), which provides specialized behavior during the schema-to-POJO conversion process.
- **Constructor Inclusion**: Automatically adds constructors to the generated POJOs, allowing for flexible instantiation of objects, whether arguments are provided or not.
- **Extensibility**: Designed to work as a drop-in extension for **jsonschema2pojo**, **js2pets** can be further customized through additional configuration.

### Dependencies

- **jsonschema2pojo**: Provides the core functionality for transforming JSON schemas into Java POJOs. **js2pets** builds on top of this tool.
- **Apache Commons Lang3**: Utilized for additional string manipulation and utility functions that are not natively available in the JDK.
- **Apache Commons Collections4**: Provides extended collection handling features, which are used in custom rule implementations to simplify and optimize data structures.

### Maven and Gradle Support

**js2pets** is designed to integrate with both Maven and Gradle, allowing users to choose their preferred build system. By simply configuring the respective build files, users can take advantage of the custom rule factory.

### CI/CD Pipeline

The CI/CD pipeline for **js2pets** ensures consistent quality and reliability, making the project easy to maintain and use:

1. **Build and Test**: Automatically validates the functionality of **js2pets** across different configurations of **jsonschema2pojo**.
2. **Static Code Analysis**: Enforced through tools like SonarCloud, ensuring high code quality and adherence to best practices.
3. **Release Process**: Automates versioning and publishing to Maven Central, allowing easy distribution and updates for users.

### Release Pipeline

The release process for **js2pets** follows a structured pipeline to ensure a smooth and predictable release cycle:

- **Automated Builds**: Builds are triggered on specific branches (e.g., main, release) to automate testing, building, and artifact generation.
- **Versioning and Publishing**: Ensures new versions of **js2pets** are properly versioned, signed, and published to the Maven Central repository for general use.

## Directory Structure
- `src/main/java`: Contains the core source code for **js2pets**, including the custom rule factories and enhancements.
- `src/test/java`: Includes test cases that ensure **js2pets** behaves correctly when generating POJOs.
- `.github/workflows`: CI/CD pipeline configuration, defining build, test, and release workflows.
- `pom.xml`: The project’s build configuration files, containing dependencies, plugins, and project metadata.