# Lab 11: Mutation Testing with PIT

**Name:** ANAR BATBOLD  
**Student code:** B170910823

## Environment

`java -version`:

```text
openjdk version "17.0.21.0.2" 2026-10-22 LTS
OpenJDK Runtime Environment Microsoft-15779939 (build 17.0.21.0.2+1-LTS)
OpenJDK 64-Bit Server VM Microsoft-15779939 (build 17.0.21.0.2+1-LTS, mixed mode, sharing)
```

`mvn -version`:

```text
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)
Maven home: C:\apache-maven-3.9.16
Java version: 17.0.21.0.2, vendor: Microsoft, runtime: C:\Program Files\Microsoft\jdk-17.0.21.21-hotspot
Default locale: en_US, platform encoding: Cp1252
OS name: "windows 11", version: "10.0", arch: "amd64", family: "Windows"
```

## Initial measurement

The starter had six passing tests. `results/jacoco-start.csv` reports 25/25 lines covered (100%) but only 38/41 branches covered. The first PIT run generated 63 mutations and killed 17 (27%), as recorded in `results/pit-start.txt`.

Line coverage says the lines ran; it does not say assertions would detect a changed return value or altered decision. The low mutation score exposes that gap: many changes to behavior passed despite every source line executing.

The full Maven and PIT console output and machine-readable JaCoCo CSV are saved as `results/mvn-verify-start.txt`, `results/pit-start.txt`, and `results/jacoco-start.csv`.
