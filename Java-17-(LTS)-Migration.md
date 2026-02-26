⚒️ **WIP: This page is in active development**

# 1. Background & Motivation
Oxalis-NG is currently built on Java 11. Java 11  (Oracle JDK) GA support ended September 2023 and the extended support window is closing(~2032). Continued use of Java 11 creates the following risks:

* Security: Running on an out-of-support JVM indicates no guaranteed security patches for most distributions (Eclipse Temurin, Microsoft, Red Hat, Azul Zulu all reached EOL in October 2024). Amazon Corretto 11 has extended support till January 2032 is the notable exception

* Dependency lock-in: Key upstream libraries are dropping Java 11 support
  - Apache CXF 4.2.x sets Java 17 as its minimum baseline

Java 17 LTS is supported through September 2029 across all major distributions, providing a stable runway for further upgrades.


# 2. Scope

Migration will be carried out through following repositories in dependency order:


1. [peppol-specifications](https://github.com/OxalisCommunity/peppol-specifications) 
2. [pkix-ocsp](https://github.com/OxalisCommunity/pkix-ocsp)
3. [commons-validator](https://github.com/OxalisCommunity/commons-certvalidator)
4. [vefa-peppol](https://github.com/OxalisCommunity/vefa-peppol)
5. [oxalis-ng](https://github.com/OxalisCommunity/oxalis-ng)

# 3. Migration Strategy

The migration of each repository will follow steps listed below:

1. **Java Version Update**: Update source and target compatibility to **Java 17** in build configuration(Maven). Refactor code to address any Java 17 specific issues or deprecations. Ensure all tests pass successfully.

2. **Dependency Updates**: Review and update all project dependencies to their latest versions that support **Java 17+**. This may involve updating the `pom.xml` files and resolving any compatibility issues that arise in the source files. Ensure all tests pass successfully after dependency updates.

3. **Deprecated API Cleanup**: Identify and address any deprecated APIs or features in the codebase. This may involve refactoring code to use alternative APIs or updating third-party libraries that rely on deprecated features. Ensure all tests pass successfully after cleanup.


This phase-wise approach will ensure a smooth transition to **Java 17** while minimizing risk of disruption.

# 4. Migration Plan

| Repository | Java Version Update | Dependency Updates | Deprecation Handling |
|------------|---------------------|--------------------|----------------------|
| peppol-specifications | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| pkix-ocsp |  |  |  |
| commons-certvalidator |  |  |  |
| vefa-peppol |  |  |  |
| oxalis-ng |  |  |  |

> Impact on build/release pipelines needs to be investigated and updated for each repository.

# 5. Known breaking changes [JDK 11 -> JDK 17]

- Use of `record` keyword is now reserved for Java record type. 
  Wildcard imports in oxalis `import org.xbill.DNS.*` conflicts with `java.lang.Record`
  Explicit import of `org.xbill.DNS.Record` is required.

- 

# 6. Migration Log

| Repository| Branch | Status | PR | Notes/Findings |
|-----------|--------|--------|----|----------------|
| peppol-specifications | `java17` | ✅ | :hourglass_flowing_sand: | [log](https://github.com/harsha-amarasiri/oxalis-ng-java17-migration-log/blob/master/1-peppol-specifications-migration-log.md)|
| pkix-ocsp | | | |  [log](./java17-migration/2-PKIX-OCSP-Migration-Log.md) |
| commons-validator | | | |  [log](./java17-migration/3-Commons-Validator-Migration-Log.md) |
| vefa-peppol | | | | [log](./java17-migration/4-Vefa-Peppol-Migration-Log.md) |
| oxalis-ng | | | | [log](./java17-migration/5-Oxalis-NG-Migration-Log.md) |

# 7. References
- [Java 17 Migration Guide](https://docs.oracle.com/en/java/javase/17/migrate/)
- [Apache CXF Migration Guide](https://cxf.apache.org/docs/migration.html)

# 8. Community Issues and Discussions

- https://github.com/OxalisCommunity/oxalis/discussions/558
- https://github.com/OxalisCommunity/Oxalis-AS4/issues/200
- https://github.com/OxalisCommunity/oxalis/discussions/676

- https://github.com/OxalisCommunity/oxalis-ng/discussions/31