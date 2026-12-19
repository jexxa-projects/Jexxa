[![Maven Central](https://img.shields.io/maven-central/v/io.jexxa/jexxa-core)](https://central.sonatype.com/artifact/io.jexxa/jexxa-core)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![CodeQL](https://github.com/jexxa-projects/Jexxa/actions/workflows/codeql-analysis.yml/badge.svg)](https://github.com/jexxa-projects/Jexxa/actions/workflows/codeql-analysis.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=jexxa-projects_Jexxa&metric=alert_status)](https://sonarcloud.io/summary/overall?id=jexxa-projects_Jexxa)
[![Java 25 LTS CI](https://github.com/jexxa-projects/Jexxa/actions/workflows/maven.yml/badge.svg)](https://github.com/jexxa-projects/Jexxa/actions/workflows/maven.yml)

# Jexxa — A Ports & Adapters Framework for Java

**Jexxa** is a lightweight, opinionated framework for building durable, modular, and testable business applications using **Domain-Driven Design** and **Hexagonal Architecture** (Ports & Adapters).

> Jexxa is not a general-purpose framework like Spring. It focuses solely on the business layer and clear system boundaries.

**Quick links:** [Why Jexxa](#why-jexxa) · [Quickstart](#quickstart) · [Key Features](#key-features) · [Ecosystem](#documentation-and-ecosystem) · [Architecture](https://jexxa-projects.github.io/Jexxa/jexxa_architecture.html) · [Reference](https://jexxa-projects.github.io/Jexxa/jexxa_reference.html) · [Tutorials](https://github.com/jexxa-projects/JexxaTutorials)

## Why Jexxa?

Business software often lives much longer than the technologies used to build it. Databases, messaging systems, and cloud providers change. Your domain knowledge should not.

Jexxa helps teams build applications where:

- Business logic remains technology-independent
- Domain models stay clean and maintainable
- Infrastructure can evolve without impacting core business code
- Architectural boundaries remain visible and enforceable
- Development teams can collaborate effectively using DDD principles

## Quickstart

**Requirements:** Java 25 or higher, and Maven or Gradle.

### Add dependencies

Jexxa offers two ways to manage dependencies:

- **Starter (recommended):** Get started quickly with a predefined set of dependencies.
- **BOM (Bill of Materials):** Select individual modules while keeping their versions consistent.

#### Option 1: Use a Starter (recommended)

The `jexxa-starter-business` provides a convenient starting point for building business applications with Jexxa.

<summary><b>Maven</b></summary>

```xml
<dependencies>
    <dependency>
        <groupId>io.jexxa</groupId>
        <artifactId>jexxa-starter-business</artifactId>
        <version>10.0.0</version>
    </dependency>

    <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-simple</artifactId>
        <version>2.0.20</version>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```


<summary><b>Gradle (Groovy DSL)</b></summary>

```groovy
dependencies {
    implementation 'io.jexxa:jexxa-starter-business:10.0.0'
    runtimeOnly 'org.slf4j:slf4j-simple:2.0.20'
}
```


#### Option 2: Select individual modules using the BOM

For more control over your application's dependencies, use the Jexxa BOM to manage compatible versions and include only the modules you need. In addition to `jexxa-core` and `Addend`, the BOM also manages the versions of all plugins and adapters provided by [JexxaAdapters](https://github.com/jexxa-projects/JexxaAdapters#modules).

<details>
<summary><b>Maven</b></summary>

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.jexxa</groupId>
            <artifactId>jexxa-bom</artifactId>
            <version>10.0.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>io.jexxa</groupId>
        <artifactId>jexxa-core</artifactId>
    </dependency>

    <dependency>
        <groupId>io.jexxa.adapters</groupId>
        <artifactId>adapter-rest</artifactId>
    </dependency>

    <dependency>
        <groupId>io.jexxa.adapters</groupId>
        <artifactId>adapter-jdbc</artifactId>
    </dependency>

    <dependency>
        <groupId>io.jexxa.addend</groupId>
        <artifactId>Addend</artifactId>
    </dependency>

    <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-simple</artifactId>
        <version>2.0.20</version>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

</details>

<details>
<summary><b>Gradle (Groovy DSL)</b></summary>

```groovy
dependencies {
    implementation platform('io.jexxa:jexxa-bom:10.0.0')

    implementation 'io.jexxa:jexxa-core'
    implementation 'io.jexxa.adapters:adapter-rest'
    implementation 'io.jexxa.adapters:adapter-jdbc'
    implementation 'io.jexxa.addend:Addend'

    runtimeOnly 'org.slf4j:slf4j-simple:2.0.20'
}
```

</details>

**Available adapters:** Jexxa provides optional adapters for REST, JDBC, JMS, S3, and other integrations. See [JexxaAdapters](https://github.com/jexxa-projects/JexxaAdapters#modules) for the complete list of available modules and their documentation.

**Note:** The Starter includes a predefined set of modules, while the BOM only manages dependency versions. Use the Starter for convenience or the BOM for a tailored setup.

### Hello World

```java
import io.jexxa.core.JexxaMain;
import io.jexxa.drivingadapter.rest.RESTfulRPCAdapter;

public final class HelloJexxa {
    public String greetings() {
        return "Hello Jexxa";
    }

    static void main() {
        var jexxaMain = new JexxaMain(HelloJexxa.class);

        jexxaMain
                .bind(RESTfulRPCAdapter.class).to(HelloJexxa.class)
                .run();
    }
}
```

Start the application and call the endpoint:

```shell
curl http://localhost:7501/HelloJexxa/greetings
```

`RESTfulRPCAdapter` exposes the public methods of the bound class as REST endpoints (RMI style), so `greetings()` becomes `/HelloJexxa/greetings`.


Full example: [HelloJexxa tutorial](https://github.com/jexxa-projects/JexxaTutorials/tree/main/HelloJexxa)

### Beyond Hello World

Hello World only shows a driving adapter. The core idea of Jexxa is that your domain code stays unchanged when you swap infrastructure, for example from an in-memory repository to a JDBC database. See the [JexxaTutorials](https://github.com/jexxa-projects/JexxaTutorials) for complete examples.


### Configuration

Jexxa reads `jexxa-application.properties` from the classpath.

- [Example configuration](https://github.com/jexxa-projects/Jexxa/blob/master/jexxa-web/src/test/resources/jexxa-application.properties)
- [Configuration reference](https://jexxa-projects.github.io/Jexxa/jexxa_reference.html#_application_configuration)


## Key Features

* Technology-agnostic core: Clean separation of domain logic and infrastructure, following the Ports & Adapters architecture.
* Visible control flow: Explicit orchestration of application logic without hidden framework mechanisms.
* Team-friendly design: Supports cross-functional teams and Domain-Driven Design (DDD).
* Modular infrastructure adapters: REST (RPC style), JMS, JDBC, in-memory persistence, Kafka, and S3 storage through [JexxaAdapters](https://github.com/jexxa-projects/JexxaAdapters#modules)
* Flexible dependency management: Scenario-specific starters for quick setup and a centralized BOM for selecting individual modules with compatible versions.
* Resilient integration patterns: Transactional outbox, fail-fast startup, and controlled retry strategies.
* Automated architecture validation: Architectural rules included in Jexxa’s Maven archetype help enforce architectural boundaries and prevent architecture erosion.
  
### Architecture at a glance

![System-Architecture](./docs/images/hexagon.png)

All arrows show source-code dependencies: every adapter depends on the business core, never the other way round (dependency inversion).

Read more in the [architecture overview](https://jexxa-projects.github.io/Jexxa/jexxa_architecture.html).

### Jexxa in Practice

The architectural principles behind Jexxa have been applied in industrial production environments since 2020, including systems for blast furnace, steelworks, and rolling mill processes. Such systems must remain maintainable for decades while integrating both legacy systems and modern cloud-native technologies.

Jexxa has also been evaluated in SaaS and cybersecurity environments. Based on package download telemetry, artifacts of the Jexxa Projects ecosystem are used by organizations across industries such as cybersecurity, SaaS, fintech, analytics, and industrial manufacturing.

Whether in a steel plant or a cloud platform, the challenge is the same: complex business logic that must stay stable for a long time. Jexxa addresses it by keeping that logic independent of databases, messaging systems, and frontends.


## Requirements and Compatibility

- Java **25 or higher**
- Maven or Gradle

### Why Java 25?

Java 25 is not technically essential for Jexxa. Requiring a current LTS release is a deliberate decision: the Jexxa Projects ecosystem is designed to connect legacy and modern systems, and any component that integrates legacy systems should itself be built on a modern language level. This keeps integration code maintainable and encourages updating legacy landscapes instead of conserving them.


## Documentation and Ecosystem

- [JexxaTutorials](https://github.com/jexxa-projects/JexxaTutorials): sample projects and usage patterns
- [JexxaArchetypes](https://github.com/jexxa-projects/JexxaArchetypes): Maven archetypes for a quick start
- [Reference guide](https://jexxa-projects.github.io/Jexxa/jexxa_reference.html)
- [Architecture overview](https://jexxa-projects.github.io/Jexxa/jexxa_architecture.html)
- [Build instructions](https://github.com/jexxa-projects/Jexxa/blob/master/docs/BUILD.md)

### Related projects

- [Addend](https://github.com/jexxa-projects/Addend): domain annotations for DDD
- [JLegMed](https://github.com/jexxa-projects/JLegMed): semantic bridging of legacy and modern systems
- [DigiSpine](https://github.com/jexxa-projects/DigiSpine): digital backbone for functionally networking business applications, based on domain events across domain boundaries

### Built with

- [ClassGraph](https://github.com/classgraph/classgraph)
- [Javalin](http://javalin.io/)

## Open Source and Commercial Services

**Jexxa is and will remain open source.** Using the project does not require a commercial agreement.

Organizations that want dedicated support can use optional consulting and implementation services from [MCR Industrial Intelligence](https://mcr-intelligence.de) for domain-driven architecture and integration into existing system landscapes.

## Contributing

Contributions are welcome:

- Open an issue to start a discussion
- Submit a PR with tests and updated documentation
- Questions or suggestions? Open an issue or start a [GitHub Discussion](https://github.com/jexxa-projects/Jexxa/discussions)

## License

- Source code: [Apache 2.0 License](https://github.com/jexxa-projects/Jexxa/blob/master/LICENSE) ([TLDR legal](https://tldrlegal.com/license/apache-license-2.0-(apache-2.0)))
- Documentation: [Creative Commons](https://creativecommons.org/licenses/by/4.0/)
- © 2020–2026 Michael Repplinger
