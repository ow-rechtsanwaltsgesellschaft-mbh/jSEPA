```yaml
---
type: dependencies
repo: jSEPA
file: pom.xml
packaging: jar
camunda-version: keine
parent-pom: nicht ermittelbar
is-process-application: false
analyzed: 2026-07-04
---
```

# Abhaengigkeiten: jSEPA

## Repo-Typ
Shared Library – eigenständige JAR-Bibliothek ohne Camunda-Anbindung, vermutlich zur SEPA-XML-Generierung/-Verarbeitung.

## Camunda-Stack
Keine Camunda-Abhängigkeiten vorhanden. Kein Process Application Deployment.

## OW Shared JARs
Keine OW-internen Shared JARs als Abhängigkeiten deklariert.

## OW DTO-JARs
Keine OW-DTO-Abhängigkeiten vorhanden.

## Externe Integrationen

| Abhängigkeit | Version | Zweck |
|---|---|---|
| `jakarta.xml.bind:jakarta.xml.bind-api` | `${jakarta.jaxb.version}` | JAXB API – XML-Binding (SEPA-XML-Schemata) |
| `org.glassfish.jaxb:jaxb-runtime` | `${jakarta.jaxb.version}` | JAXB Runtime-Implementierung (GlassFish RI) |
| `commons-validator:commons-validator` | `${commons.validator.version}` | Validierung (IBAN, BIC, Pflichtfelder) |
| `org.junit.jupiter:junit-jupiter-engine` | `${junit.version}` | Test – JUnit 5 Engine |
| `org.junit.jupiter:junit-jupiter-params` | `${junit.version}` | Test – parametrisierte Tests |
| `org.assertj:assertj-core` | `${assertj.version}` | Test – Assertions |

## Auffaelligkeiten

- **Reine Utility-Library**: Keine Web-, Camunda- oder Datenbankabhängigkeiten – die JAR ist bewusst schlank gehalten und deploymentunabhängig.
- **JAXB statt Jackson**: Verwendung von JAXB (nicht JSON) deutet auf generierte Klassen aus SEPA-XSD-Schemata hin (pain.001, pain.008 o. ä.).
- **Versionsvariablen nicht aufgelöst**: `${jakarta.jaxb.version}`, `${commons.validator.version}`, `${junit.version}`, `${assertj.version}` werden über Parent-POM oder Properties-Block definiert – konkrete Versionen [nicht ermittelbar].
- **Parent-POM**: Nicht aus den vorliegenden Daten ableitbar – [nicht ermittelbar].
- **Kein `scope: provided`** für JAXB-Runtime sichtbar – könnte zu Klassenpfadkonflikten führen, wenn die JAR in einem Java-EE-Container deployed wird, der JAXB bereits mitbringt.