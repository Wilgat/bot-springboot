Here is the **full detailed version** for the **Java 25** path (using Amazon Corretto 25 + Maven 3.9.12 + Spring Boot 3.4.x).

This is the modern / recommended path in 2026 — Spring Boot 3.x is actively maintained, receives security updates, supports virtual threads, better observability, AOT compilation with GraalVM Native, and is fully compatible with Java 21 and Java 25.

### Full Script – Java 25 + Spring Boot 3.4.5

```bash
#!/usr/bin/env bash
#
# Automatic setup script – MODERN PATH (2026)
#   1. Install / verify SDKMAN!
#   2. Install Amazon Corretto 25.0.2
#   3. Install Maven 3.9.12
#   4. Create minimal Spring Boot 3.4.5 Hello World project
#   5. Build & run it (listens on 0.0.0.0:8080)
#
# No set -e / set -u / pipefail used — explicit checks only

JAVA_VERSION="25.0.2-amzn"           # or use "25-amzn" for latest patch
MAVEN_VERSION="3.9.12"
SPRING_BOOT_VERSION="3.4.5"          # stable & recommended in early 2026

echo ""
echo "===================================================================="
echo " Starting automatic SDKMAN + Java ${JAVA_VERSION} + Maven ${MAVEN_VERSION}"
echo " + Spring Boot ${SPRING_BOOT_VERSION} Hello World setup"
echo "===================================================================="
echo ""

# ────────────────────────────────────────────────────────────────
# 1. Install / verify SDKMAN!
# ────────────────────────────────────────────────────────────────
echo "→ 1. Checking SDKMAN..."

if [ -d "$HOME/.sdkman" ] && command -v sdk >/dev/null 2>&1; then
    echo "   SDKMAN already installed."
else
    echo "   Installing SDKMAN..."
    curl -s "https://get.sdkman.io" | bash
    if [ $? -ne 0 ]; then
        echo "Error: SDKMAN installation failed."
        exit 1
    fi

    source "$HOME/.sdkman/bin/sdkman-init.sh" 2>/dev/null || {
        echo "Warning: Could not source sdkman-init.sh in current shell."
        echo "         Open a new terminal after this script finishes."
    }
fi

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
# 2. Install & activate Java 25 (Amazon Corretto)
# ────────────────────────────────────────────────────────────────
echo ""
echo "→ 2. Installing / switching to Java ${JAVA_VERSION} ..."

sdk install java "${JAVA_VERSION}" </dev/null || {
    echo "Error: Failed to install java ${JAVA_VERSION}"
    exit 1
}

sdk default java "${JAVA_VERSION}" >/dev/null 2>&1
sdk use     java "${JAVA_VERSION}" >/dev/null 2>&1 || {
    echo "Warning: sdk use failed — open new terminal if java not found"
}

echo -n "→ Verifying Java ... "
if command -v java >/dev/null 2>&1; then
    JAVA_VER=$(java -version 2>&1 | head -n 1)
    echo "OK"
    echo "   ${JAVA_VER}"
    echo "   PATH includes: $(dirname "$(command -v java)")"
else
    echo "FAILED — java command not found"
    echo "Current PATH: $PATH"
    exit 1
fi

# ────────────────────────────────────────────────────────────────
# 3. Install & activate Maven 3.9.12
# ────────────────────────────────────────────────────────────────
echo ""
echo "→ 3. Installing Maven ${MAVEN_VERSION} ..."

sdk install maven "${MAVEN_VERSION}" </dev/null || {
    echo "Error: Failed to install maven ${MAVEN_VERSION}"
    exit 1
}

sdk default maven "${MAVEN_VERSION}" >/dev/null 2>&1
sdk use     maven "${MAVEN_VERSION}" >/dev/null 2>&1 || true

echo -n "→ Verifying Maven ... "
if command -v mvn >/dev/null 2>&1; then
    MVN_VER=$(mvn --version | head -n 1)
    echo "OK"
    echo "   ${MVN_VER}"
    echo "   PATH includes: $(dirname "$(command -v mvn)")"
else
    echo "FAILED — mvn command not found"
    exit 1
fi

# ────────────────────────────────────────────────────────────────
# 4. Create minimal Spring Boot 3.4.5 project
# ────────────────────────────────────────────────────────────────
echo ""
echo "→ 4. Creating minimal Spring Boot ${SPRING_BOOT_VERSION} project..."

PROJECT_DIR="$HOME/spring-boot-hello-java25"

if [ -d "$PROJECT_DIR" ]; then
    echo "   Directory exists — removing it first"
    rm -rf "$PROJECT_DIR"
fi

mkdir -p "$PROJECT_DIR"
cd "$PROJECT_DIR" || exit 1

# ── pom.xml ──────────────────────────────────────────────────────
cat > pom.xml << EOF
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>hello-java25</artifactId>
    <version>0.0.1</version>
    <name>hello-java25</name>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>${SPRING_BOOT_VERSION}</version>
        <relativePath/>
    </parent>

    <properties>
        <java.version>25</java.version>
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

# ── HelloApplication.java ────────────────────────────────────────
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
        return "Hello from Spring Boot " +
               org.springframework.boot.SpringBootVersion.getVersion() +
               " running on Java " +
               System.getProperty("java.version") +
               " (Corretto via SDKMAN!)";
    }
}
EOF

# ── application.properties ───────────────────────────────────────
mkdir -p src/main/resources
cat > src/main/resources/application.properties << 'EOF'
server.port=8080
server.address=0.0.0.0
management.endpoints.web.exposure.include=info,health
EOF

echo "   Project created → ${PROJECT_DIR}"

# ────────────────────────────────────────────────────────────────
# 5. Build & run
# ────────────────────────────────────────────────────────────────
echo ""
echo "→ 5. Building application ..."

mvn clean package -DskipTests
if [ $? -ne 0 ]; then
    echo "Maven build failed!"
    echo "Try manually: cd ${PROJECT_DIR} && mvn clean package"
    exit 1
fi

echo ""
echo "===================================================================="
echo "  Spring Boot ${SPRING_BOOT_VERSION} is starting..."
echo "  → Open:  http://localhost:8080"
echo "  → Info:  http://localhost:8080/actuator/info"
echo "  Press Ctrl+C to stop"
echo "===================================================================="
echo ""

java -jar target/hello-java25-0.0.1.jar
```

### How to use the script

1. Save it → e.g. `setup-java25-springboot.sh`
2. Make executable  
   ```bash
   chmod +x setup-java25-springboot.sh
   ```
3. Run  
   ```bash
   ./setup-java25-springboot.sh
   ```

### Possible Spring Boot versions in March 2026 (realistic overview)

| Branch     | Latest stable / patch   | Min Java | Max tested Java | OSS support until (approx) | Commercial / extended | Recommended for new projects? | Notes / when to use |
|------------|---------------------------|----------|-----------------|-----------------------------|------------------------|-------------------------------|----------------------|
| 1.x        | 1.5.22.RELEASE            | 6        | 8               | 2019                        | No                     | No                            | Legacy only – avoid |
| 2.7.x      | 2.7.18                    | 8        | 21 (community patches) | Nov 2023 (community)<br>extended ~2025–2026 | Yes (VMware/Tanzu)     | Only if forced to Java 8      | Last Java 8 line – use if legacy deps |
| 3.0.x      | 3.0.13                    | 17       | 21              | Aug 2024                    | Yes                    | No (use 3.3/3.4)              | First Jakarta EE line |
| 3.1.x      | 3.1.12                    | 17       | 21              | Nov 2024                    | Yes                    | No (use newer)                | Good virtual thread support |
| 3.2.x      | 3.2.10                    | 17       | 22              | May 2025                    | Yes                    | Sometimes                     | Still maintained in 2026 |
| **3.3.x**  | 3.3.5                     | 17       | 23              | Nov 2025                    | Yes                    | Yes                           | Very stable in early 2026 |
| **3.4.x**  | **3.4.5** (used in script)| 17       | **25**          | **May 2026**                | Yes                    | **Yes – recommended**         | Best balance stability + new features |
| 3.5.x      | 3.5.0–M2 / RC (pre)       | 17       | 25+             | ~Nov 2026                   | Yes                    | Evaluation only               | Adds more observability, Micrometer 2.x |
| 3.6.x+     | Not released yet          | 17+      | 25+ / 29?       | —                           | —                      | No                            | Expected late 2026 |

**Quick decision guide – March 2026**

- Must stay on **Java 8** → Spring Boot **2.7.18**
- New project, modern features, long-term support → **3.4.5** or latest 3.4.x patch
- Want to experiment with upcoming features → **3.5.0** milestone / RC
- Corporate policy forces older Java → stay on 2.7.x + extended support contract

Let me know if you want:

- the same script but for Spring Boot 3.3.x / 3.5.0-Mx
- actuator + prometheus + grafana quick setup
- native image compilation with GraalVM 25
- comparison table between 3.3 / 3.4 / 3.5

Happy coding! 🚀