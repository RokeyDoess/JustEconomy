# Contributing

Bug reports, documentation fixes, and focused pull requests are welcome. Check [existing issues](https://github.com/RokeyDoess/JustEconomy/issues) and discuss any larger changes before implementing them.

## Reporting a problem

Use the [issue forms](https://github.com/RokeyDoess/JustEconomy/issues/new/choose). Include the plugin, Paper, Java, and Vault or VaultUnlocked versions, along with the commands, permissions, or settings involved. Follow the [security policy](SECURITY.md) for security reports.

## Pull requests

Explain what changes for server owners and how you checked it. Update the commands, configuration, or storage docs when behavior changes.

Test economy changes on a disposable server with Vault or VaultUnlocked. Cover failed transfers, cancelled teleports, and restart behavior when those paths are affected. For storage or import changes, check that existing balances can be read and restored. Leave server folders, databases, player files, and logs out of commits.

## Build checks

Use Java 25 and run `./mvnw verify` from the project root (`.\mvnw.cmd verify` on Windows). This runs the unit tests and builds the JAR under `target/`. See the [development checks](docs/development.md) for the isolated integration suite.

Contributions use the project's [GPL-3.0 license](LICENSE).
