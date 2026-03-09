**SDKMAN!** (often written as SDKMAN) is a popular command-line tool for managing multiple versions of **Software Development Kits** — primarily focused on the **JVM ecosystem**.

It allows you to easily **install**, **switch between**, **set defaults**, and **remove** different versions of tools like:

- Java (many distributions: Temurin, Zulu, GraalVM, Oracle, Microsoft, Amazon Corretto…)
- Maven, Gradle, SBT
- Kotlin, Scala, Groovy
- Spring Boot, Micronaut, Vert.x, Quarkus
- VisualVM, jbang, etc.

Website: https://sdkman.io/

It is especially useful for developers who need to work with different Java versions or build tools across projects without polluting the system.

### Installation (2026 — current method)

Open a new terminal (macOS, Linux, or WSL on Windows) and run:

```bash
curl -s "https://get.sdkman.io" | bash
```

After the script finishes:

1. Either open a **new terminal** window/tab, **or** run this in the current one:

```bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

2. Verify it works:

```bash
sdk version
```

You should see something like:

```
SDKMAN 5.xx.x+xxx
```

(or a newer version in 2026)

**Note for Windows users**: SDKMAN works well via **WSL2**, **Git Bash**, or **Cygwin** — native Windows CMD/PowerShell is not supported directly.

### Basic Usage Examples

```bash
# See all available candidates (Java, Maven, Gradle…)
sdk list
```

```bash
# See all available Java versions
sdk list java
```

Typical output includes identifiers like:

- 21.0.2-tem (Eclipse Temurin)
- 17.0.10-graal
- 11.0.22-ms
- etc.

```bash
# Install latest stable Java (usually Temurin)
sdk install java
```

```bash
# Install a specific version
sdk install java 21.0.2-tem
```

```bash
# Install and immediately set as default
sdk install java 17.0.10-tem && sdk default java 17.0.10-tem
```

```bash
# Switch version only in current shell (very useful per-project)
sdk use java 11.0.22-tem
```

```bash
# See what is currently active
sdk current
# or for one candidate
sdk current java
```

```bash
# Set a default version (affects new shells)
sdk default java 17.0.10-tem
```

```bash
# Uninstall something you no longer need
sdk uninstall java 11.0.22-tem
```

### Keeping SDKMAN and the candidate list up-to-date

```bash
# Update the list of available versions (important!)
sdk update
# or just 'sdk u' for short

# Update SDKMAN itself to the latest version
sdk selfupdate
# or 'sdk selfupdate force' if you want to force it
```

### Other frequently used commands

```bash
sdk help               # general help
sdk help install       # detailed help for a subcommand
sdk offline enable     # work without internet (after initial update)
sdk flush metadata     # clear cached metadata if something looks stale
```

### Quick everyday workflow example (Java developer)

```bash
# Fresh terminal — see what's available
sdk list java

# Install two versions you need
sdk install java 21.0.2-tem
sdk install java 17.0.10-tem

# Set 21 as your default for new shells
sdk default java 21.0.2-tem

# But for this legacy project you need Java 17
cd ~/projects/legacy-app
sdk use java 17.0.10-tem     # only this shell uses 17

# Verify
java -version
```

That's the core of SDKMAN! — very lightweight and fast compared to manually managing `/opt` or `/usr/lib/jvm` folders.

Enjoy! 🚀