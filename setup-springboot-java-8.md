### Full Script Source Code

Here is the complete source code for the Bash script that automates the setup of SDKMAN!, Java 8 (using Amazon Corretto 8.0.472-amzn), Maven 3.9.12, and a minimal Spring Boot Hello World project (using Spring Boot 2.7.18, which is compatible with Java 8). This script does **not** use any `set` options (e.g., no `set -e`, `set -u`, `set -o pipefail`) and relies on explicit error checking with `|| { echo "Error"; exit 1; }`.

```bash
#!/usr/bin/env bash
#
# Automatic setup script:
#   1. Install SDKMAN!
#   2. Install Java 8 (Amazon Corretto)
#   3. Install Maven 3.9.12
#   4. Create minimal Spring Boot 2.7.18 Hello World project
#   5. Build & run it (listens on 0.0.0.0:8080)
#
# No set -e / set -u / pipefail used — explicit checks only

echo ""
echo "=============================================================="
echo " Starting automatic SDKMAN + Java 8 + Maven + Spring Boot setup"
echo "=============================================================="
echo ""

# ────────────────────────────────────────────────────────────────
# 1. Install SDKMAN! if not already present
# ────────────────────────────────────────────────────────────────
echo "→ Checking if SDKMAN is already installed..."

if [ -d "$HOME/.sdkman" ] && command -v sdk >/dev/null 2>&1; then
    echo "   SDKMAN already installed."
else
    echo "   Installing SDKMAN..."
    curl -s "https://get.sdkman.io" | bash
    if [ $? -ne 0 ]; then
        echo "Error: SDKMAN installation failed."
        exit 1
    fi

    # Source it in current session
    source "$HOME/.sdkman/bin/sdkman-init.sh" 2>/dev/null || {
        echo "Warning: Could not source sdkman-init.sh in current shell."
        echo "         You may need to open a new terminal after this script finishes."
    }
fi

# Verify SDKMAN function is available
echo -n "→ Verifying SDKMAN ... "
if type sdk >/dev/null 2>&1; then
    echo "OK  (sdk is a function)"
    sdk version | head -n 1
else
    echo "FAILED — sdk command not found"
    echo "Try opening a new terminal and re-run this script."
    exit 1
fi

# ────────────────────────────────────────────────────────────────
# 2. Install Java 8 (Amazon Corretto 8 — reliable & free)
# ────────────────────────────────────────────────────────────────
echo ""
echo "→ Installing / switching to Java 8 (Corretto) ..."

sdk install java 8.0.472-amzn </dev/null || {
    echo "Error: Failed to install java 8.0.472-amzn"
    exit 1
}

# Make it default (affects new shells)
sdk default java 8.0.472-amzn >/dev/null 2>&1

# Force current shell to use it
sdk use java 8.0.472-amzn >/dev/null 2>&1 || {
    echo "Warning: sdk use failed — you may need to open new terminal"
}

# Verify
echo -n "→ Verifying Java ... "
if command -v java >/dev/null 2>&1; then
    JAVA_VER=$(java -version 2>&1 | head -n 1)
    echo "OK"
    echo "   $JAVA_VER"
    echo "   PATH includes: $(dirname "$(command -v java)")"
else
    echo "FAILED — java command not found in PATH"
    echo "Current PATH: $PATH"
    exit 1
fi

# ────────────────────────────────────────────────────────────────
# 3. Install Maven 3.9.12
# ────────────────────────────────────────────────────────────────
echo ""
echo "→ Installing Maven 3.9.12 ..."

sdk install maven 3.9.12 </dev/null || {
    echo "Error: Failed to install maven 3.9.12"
    exit 1
}

sdk default maven 3.9.12 >/dev/null 2>&1
sdk use maven 3.9.12 >/dev/null 2>&1 || true

# Verify
echo -n "→ Verifying Maven ... "
if command -v mvn >/dev/null 2>&1; then
    MVN_VER=$(mvn --version | head -n 1)
    echo "OK"
    echo "   $MVN_VER"
    echo "   PATH includes: $(dirname "$(command -v mvn)")"
else
    echo "FAILED — mvn command not found"
    exit 1
fi

# ────────────────────────────────────────────────────────────────
# 4. Create minimal Spring Boot 2.7 Hello World project
# ────────────────────────────────────────────────────────────────
echo ""
echo "→ Creating minimal Spring Boot 2.7 Hello World project..."

PROJECT_DIR="$HOME/spring-boot-hello-sdkman"

if [ -d "$PROJECT_DIR" ]; then
    echo "   Directory $PROJECT_DIR already exists — removing it first"
    rm -rf "$PROJECT_DIR"
fi

mkdir -p "$PROJECT_DIR"
cd "$PROJECT_DIR" || exit 1

# Create minimal pom.xml (Spring Boot 2.7.18 + Java 8)
cat > pom.xml << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>hello-sdkman</artifactId>
    <version>0.0.1</version>
    <packaging>jar</packaging>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.7.18</version>
    </parent>

    <properties>
        <java.version>1.8</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
EOF

# Create main application class
mkdir -p src/main/java/com/example
cat > src/main/java/com/example/HelloApplication.java << 'EOF'
package com.example;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController
public class HelloApplication {

    public static void main(String[] args) {
        SpringApplication.run(HelloApplication.class, args);
    }

    @GetMapping("/")
    public String home() {
        return "Hello from Spring Boot (Java 8 + Maven 3.9.12 via SDKMAN!)";
    }
}
EOF

# Create very basic application.properties (optional but nice)
mkdir -p src/main/resources
cat > src/main/resources/application.properties << 'EOF'
server.port=8080
server.address=0.0.0.0
EOF

echo "   Project created in: $PROJECT_DIR"

# ────────────────────────────────────────────────────────────────
# 5. Build & run the application
# ────────────────────────────────────────────────────────────────
echo ""
echo "→ Building Spring Boot application ..."

mvn clean package -DskipTests >/dev/null 2>&1
if [ $? -ne 0 ]; then
    echo "Maven build failed!"
    echo "You can try manually: cd $PROJECT_DIR && mvn clean package"
    exit 1
fi

echo ""
echo "=============================================================="
echo " Starting Spring Boot application..."
echo " Listen at: http://localhost:8080  (or any IP of this machine)"
echo " Press Ctrl+C to stop"
echo "=============================================================="
echo ""

# Run it
java -jar target/hello-sdkman-0.0.1.jar
```

### Detailed Explanation and Steps

This script is a self-contained Bash automation tool designed to set up a development environment for a simple Spring Boot application using Java 8 and Maven 3.9.12, managed via SDKMAN!. It avoids "strict mode" options (like `set -euo pipefail`) to prevent subtle bugs in complex scripts, instead using explicit error checks after key commands. The script is linear, with clear sections divided by comments and echoes for readability.

#### Overall Design Principles
- **Portability**: Uses `/usr/bin/env bash` for broader compatibility (works on Linux, macOS, WSL).
- **Idempotency**: Checks if SDKMAN! is already installed; removes existing project dir if present.
- **Verification**: After each major step, it verifies success (e.g., `type sdk`, `java -version`, `mvn --version`).
- **Output**: Echoes progress, errors, and verification results for user feedback.
- **Dependencies**: Requires `curl` (for SDKMAN! install) and `unzip` (implicitly for SDKMAN!). If missing, install via package manager (e.g., `apt install curl unzip` on Ubuntu).
- **Project Location**: Creates the Spring Boot project in `$HOME/spring-boot-hello-sdkman`.
- **Spring Boot Choices**: Uses 2.7.18 (last Java 8-compatible version); minimal web starter; listens on all interfaces (0.0.0.0:8080) for accessibility.

#### Step-by-Step Breakdown
1. **Header and Initial Echoes** (Lines 1–15):
   - Shebang (`#!/usr/bin/env bash`) specifies the interpreter.
   - Comments explain the script's purpose and strict mode avoidance.
   - Echoes a banner for visual separation and user notification.

2. **Step 1: Install and Verify SDKMAN!** (Lines 18–43):
   - Checks if `~/.sdkman` dir exists and `sdk` command is available.
   - If not, downloads and runs the installer via `curl | bash`.
   - Explicit check: `if [ $? -ne 0 ]` exits on failure.
   - Sources `sdkman-init.sh` to make `sdk` available in the current shell (with warning if fails).
   - Verifies with `type sdk` (checks if it's a function); prints version if OK, else exits.

3. **Step 2: Install and Verify Java 8** (Lines 46–69):
   - Installs Amazon Corretto 8.0.472-amzn (reliable for Java 8 LTS).
   - Sets as default (`sdk default`) and uses in current shell (`sdk use`).
   - Explicit check on install failure.
   - Verifies: Checks if `java` is in PATH, prints `java -version` and PATH snippet.

4. **Step 3: Install and Verify Maven 3.9.12** (Lines 72–91):
   - Similar to Java: Installs, sets default, uses in current shell.
   - Explicit failure check.
   - Verifies: Checks `mvn` in PATH, prints `mvn --version` and PATH.

5. **Step 4: Create Spring Boot Project** (Lines 94–162):
   - Defines project dir (`$HOME/spring-boot-hello-sdkman`); removes if exists.
   - Creates dir and cds into it (exits if fails).
   - Generates `pom.xml`: Minimal Maven config with Spring Boot 2.7.18 parent, Java 1.8, web starter, and repackager plugin.
   - Generates `HelloApplication.java`: Basic `@SpringBootApplication` with a `@RestController` and `/` endpoint returning a hello message.
   - Generates `application.properties`: Sets port 8080 and binds to 0.0.0.0 (all interfaces).
   - Echoes creation confirmation.

6. **Step 5: Build and Run the Application** (Lines 165–183):
   - Runs `mvn clean package -DskipTests` (quiet output).
   - Explicit check: Exits if build fails, suggests manual retry.
   - Echoes startup banner.
   - Runs the JAR with `java -jar` (blocks until Ctrl+C).

#### How to Run the Script
- Save as `setup-java8-springboot.sh`.
- Make executable: `chmod +x setup-java8-springboot.sh`.
- Run: `./setup-java8-springboot.sh`.
- Expected runtime: 1–5 minutes (downloads may vary).
- After run: App starts; test with `curl http://localhost:8080` (should return hello message).
- Troubleshooting: If sourcing fails, open a new terminal and rerun. Ensure internet for downloads.

### Possible Spring Boot Versions

Spring Boot has multiple release lines. Here's a table of major versions, their Java compatibility, support status (as of March 2026), and notes. Focus is on those usable with Java 8/Maven 3.9.12, but includes newer for context.

| Version Line | Key Releases                  | Minimum Java | Max Tested Java | Support Status (2026) | Notes / Recommendations |
|--------------|-------------------------------|--------------|-----------------|-----------------------|--------------------------|
| **1.x**     | 1.5.22 (last)                 | 6            | 8               | End-of-life (EOL since 2019) | Avoid – insecure; only for very legacy systems. Compatible with Java 8. |
| **2.0.x–2.7.x** | 2.7.18 (last in 2.x)         | 8            | 17 (2.7+ patches support 21) | Community EOL (2023); commercial extended via VMware/Tanzu until ~2025–2026 | Best for Java 8: Use 2.7.18 for stability. Full Java 8 support; last free updates. |
| **3.0.x–3.4.x** | 3.4.5 (stable as of early 2026) | 17           | 25              | Active (OSS until 2027+; commercial longer) | Not for Java 8 – requires 17+. Great for modern apps; supports virtual threads, GraalVM native. Use with Java 25. |
| **3.5.x+ (upcoming)** | 3.5.0-M1 (pre-release)      | 17           | 25+             | In development        | Experimental; adds more AI/ML integrations, better observability. Not stable yet. |

- **Choosing a Version**: For Java 8, stick to **2.7.18** (as in the script). For new projects, migrate to **3.4.x** with Java 17/21/25. Check official docs for patches: https://spring.io/projects/spring-boot#learn (browse "Reference Documentation" for each version). Maven 3.9.12 works with all listed versions. If using newer Java, update `java.version` in `pom.xml` accordingly.