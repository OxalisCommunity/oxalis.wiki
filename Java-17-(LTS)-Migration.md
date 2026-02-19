⚒️ **WIP: This page is in active development**

# 1. Background & Motivation
Oxalis-NG is currently built on Java 11. Java 11  (Oracle JDK) GA support ended September 2023 and the extended support window is closing(~2032). Continued use of Java 11 creates the following risks:

* Security: Running on an out-of-support JVM indicates no guaranteed security patches for most distributions (Eclipse Temurin, Microsoft, Red Hat, Azul Zulu all reached EOL in October 2024). Amazon Corretto 11 has extended support till January 2032 is the notable exception

* Dependency lock-in: Key upstream libraries are dropping Java 11 support:
  - Apache CXF 4.2.x sets Java 17 as its minimum baseline



Java 17 LTS is supported through September 2029 across all major distributions, providing a stable runway for further upgrades.
