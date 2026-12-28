# Cryptographic Algorithms with GUI

Desktop app written in Java 19 and JavaFX 19 for a university course. Each screen lets you enter inputs, run one classic cryptography or number theory algorithm, and view or save the output.

> Note: This is a coursework demo built to study the math behind these algorithms. Do not use it for real security, and note that `pom.xml` depends on `log4j 1.2.17` (end-of-life).

## Algorithms included

Each algorithm has a JavaFX controller in `src/main/java/com/example/cryptograhpykursovaya/` and a matching `.fxml` layout in `src/main/resources/com/example/cryptograhpykursovaya/`:

| Controller | Topic |
| --- | --- |
| `DiffieHellmanController` | Diffie-Hellman key exchange |
| `ElGamalController` | ElGamal encryption and decryption |
| `RSAController` | RSA encryption and decryption |
| `ShamirController` | Shamir's secret sharing |
| `FeistelNetworkController` | Feistel network demo (file input/output) |
| `HashController` | Simple modular hash demo (text or file input) |
| `EvklidController` | Euclidean and extended Euclidean algorithms |
| `FastModPowController` | Fast modular exponentiation |
| `SieveOfEratosphenesController` | Sieve of Eratosthenes |

Other classes: `HelloApplication` (JavaFX entry point), `HelloController` (main menu navigation), and `LoggerUtil` (logging wrapper).

## Stack

- Java 19
- JavaFX 19 (`javafx-controls`, `javafx-fxml`)
- Maven (`javafx-maven-plugin`, `maven-shade-plugin`)
- ControlsFX, FormsFX, ValidatorFX, JUnit 5, Log4j 1.2.17

## How to run

Requires **JDK 19** and **Maven**.

```bash
mvn clean javafx:run
```

If you launch `com.example.cryptograhpykursovaya.HelloApplication` directly from an IDE instead of Maven, pass JavaFX VM options pointing to your local JavaFX 19 SDK:

```text
--module-path "<path-to>/javafx-sdk-19/lib" --add-modules javafx.controls,javafx.fxml
```

## Notes

- The package name keeps the original typo `com.example.cryptograhpykursovaya` to match `pom.xml` and the FXML files.
- UI labels, alerts, and some console logs are in Russian.
