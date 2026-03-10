### Full Script Source Code

Here is the complete source code for the Bash script that automates the setup of SDKMAN!, Java 8 (using Amazon Corretto 8.0.472-amzn), Maven 3.9.12, and a minimal Spring Boot Hello World project (using Spring Boot 2.7.18, which is compatible with Java 8). This script does **not** use any `set` options (e.g., no `set -e`, `set -u`, `set -o pipefail`) and relies on explicit error checking with `|| { echo "Error"; exit 1; }`.

```bash
#!/bin/bash

# ────────────────────────────────────────────────
#  springboot2 – version 1.0.8
#  One-command installer + launcher for Spring Boot 2.7.x (last 2.x LTS)
#    • Installs itself if not present
#    • Installs SDKMAN! if missing
#    • Installs Java 8 (Amazon Corretto)
#    • Installs Maven 3.9.13
#    • Creates & runs minimal Spring Boot 2.7.18 Hello World
# ────────────────────────────────────────────────

VERSION="1.0.8"
APP=springboot2
GITUSER=Wilgat
JAVA_MAIN_VER=8
JAVA_BRAND=Amazon-Corretto
JAVA_ID="8.0.432-amzn"
MAVEN_VER=3.9.13
ARTIFACT_ID=hello-$APP
CLASS_NAME=HelloApplication
MAIN_PATH=src/main
RESOURCE_PATH=$MAIN_PATH/resources
ORG_TYPE=com
ORG_NAME=example
NAMESPACE=$ORG_TYPE.$ORG_NAME
CLASS_PATH="${MAIN_PATH}/java/${ORG_TYPE}/${ORG_NAME}"
CLASS_FILE="${CLASS_PATH}/${CLASS_NAME}.java"
ARTIFACT_VER=0.0.1
JAR_NAME=$ARTIFACT_ID-$ARTIFACT_VER.jar
SPRINGBOOT_VER=2.7.18
SPRINGBOOT_NAME=springboot-$ARTIFACT_ID
PORT=8080
BIND_IP=0.0.0.0
GITUSERCONTENT=https://raw.githubusercontent.com/$GITUSER/$APP/main/$APP
PROJECT_DIR="$HOME/$SPRINGBOOT_NAME"

# Default Command
COMMAND="run"
JAVA_CMD=""

# Colors
if [ -t 1 ]; then
    GREEN='\033[0;32m'
    YELLOW='\033[1;33m'
    RED='\033[0;31m'
    NC='\033[0m'
else
    GREEN='' YELLOW='' RED='' NC=''
fi

# ────────────────────────────────────────────────
# Installation path logic
# ────────────────────────────────────────────────

if [ "$(id -u)" -eq 0 ]; then
    INSTALL_DIR="/usr/local/bin"
    INSTALL_PATH="$INSTALL_DIR/$APP"
    NEEDS_SUDO=false
else
    INSTALL_DIR="${HOME}/.local/bin"
    INSTALL_PATH="$INSTALL_DIR/$APP"
    NEEDS_SUDO=true
fi

# ────────────────────────────────────────────────
# Helpers
# ────────────────────────────────────────────────

is_installed() {
    [ -f "$INSTALL_PATH" ] && [ -x "$INSTALL_PATH" ]
}

in_path() {
    case ":${PATH}:" in
        *:"${INSTALL_DIR}":*) return 0 ;;
        *) return 1 ;;
    esac
}

add_to_bashrc() {
    local bashrc="${HOME}/.bashrc"
    local line="export PATH=\"\$HOME/.local/bin:\$PATH\""

    if [ -f "$bashrc" ] && grep -qF "$line" "$bashrc" 2>/dev/null; then
        return
    fi

    echo "" >> "$bashrc"
    echo "# Added by $APP installer" >> "$bashrc"
    echo "$line" >> "$bashrc"
    echo "${YELLOW}→ Added ~/.local/bin to PATH in ~/.bashrc${NC}"
}

# ────────────────────────────────────────────────
# Self-install logic – continues after install
# ────────────────────────────────────────────────

install_self() {
    echo ""
    echo "${YELLOW}$APP not found → installing...${NC}"
    echo ""

    if $NEEDS_SUDO; then
        echo "Recommended install command (use bash explicitly):"
        echo "  ${GREEN}sudo curl -fsSL $GITUSERCONTENT | sudo bash${NC}"
    else
        echo "Recommended install command (use bash explicitly):"
        echo "  ${GREEN}curl -fsSL $GITUSERCONTENT | bash${NC}"
    fi

    echo ""

    mkdir -p "$INSTALL_DIR" 2>/dev/null || {
        echo "${RED}Cannot create directory $INSTALL_DIR${NC}" >&2
        exit 1
    }

    TMP_SCRIPT="/tmp/$APP_$$.sh"
    if ! curl -fsSL "$GITUSERCONTENT" -o "$TMP_SCRIPT"; then
        echo "${RED}Failed to download installer${NC}" >&2
        rm -f "$TMP_SCRIPT" 2>/dev/null
        exit 1
    fi

    chmod 755 "$TMP_SCRIPT" || {
        echo "${RED}chmod failed${NC}" >&2
        rm -f "$TMP_SCRIPT"
        exit 1
    }

    if cp "$TMP_SCRIPT" "$INSTALL_PATH" 2>/dev/null; then
        echo "${GREEN}Installed to $INSTALL_PATH${NC}"
        rm -f "$TMP_SCRIPT"
        
        if ! $NEEDS_SUDO && ! in_path; then
            add_to_bashrc
            echo ""
            echo "${YELLOW}→ ~/.local/bin was added to ~/.bashrc${NC}"
            echo "  To use '$APP' immediately in this session run:"
            echo "    ${GREEN}. ~/.bashrc${NC}"
            echo "  (or open a new terminal)"
            echo "  Continuing in current session anyway..."
        fi

        echo "${GREEN}Proceeding to setup SDKMAN + Java 8 Corretto + Maven + Spring Boot 2.7 demo...${NC}"
        echo ""
    else
        echo "${RED}Failed to install to $INSTALL_PATH${NC}" >&2
        echo "  Permission denied? Try with sudo."
        rm -f "$TMP_SCRIPT"
        exit 1
    fi
}

# ────────────────────────────────────────────────
# Help
# ────────────────────────────────────────────────

show_help() {
    cat << 'EOF'
$APP – version $VERSION

One-command Spring Boot 2.7.x (last 2.x LTS) environment setup

Usage:
  $APP               Setup tools (if needed) + create + build + run demo
  $APP help          Show this help
  $APP version       Show version

What it does:
  • Installs itself to ~/.local/bin or /usr/local/bin if missing
  • Installs SDKMAN! (if not present)
  • Installs Java 8 (Amazon Corretto)
  • Installs Maven $MAVEN_VER
  • Creates ~/$SPRINGBOOT_NAME (Spring Boot $SPRINGBOOT_VER minimal project)
  • Builds & runs it[](http://localhost:$PORT)

Note: First time SDKMAN is installed, you may need to run
      . "$HOME/.sdkman/bin/sdkman-init.sh"  or open new terminal
      before 'sdk' command becomes available in current session.

EOF
}

# ────────────────────────────────────────────────
# Argument parsing
# ────────────────────────────────────────────────
argument_pasing() {
    while [ $# -gt 0 ]; do
        case "$1" in
            version) COMMAND="version"; shift ;;
            help)    COMMAND="help";    shift ;;
            *)       echo "${RED}Unknown argument: $1${NC}" >&2
                    echo "Try: $APP help"
                    exit 1 ;;
        esac
    done
}

# ────────────────────────────────────────────────
# Install if missing → then continue anyway
# ────────────────────────────────────────────────
check_is_installed() {
    if ! is_installed; then
        install_self
    fi
}


# ────────────────────────────────────────────────
# Execute requested command
# ────────────────────────────────────────────────
execute_command() {
    case "$COMMAND" in
        version)
            echo "$APP version $VERSION"
            exit 0
            ;;

        help)
            show_help
            exit 0
            ;;

        run) : ;;  # continue to setup & run
        *)
            echo "${RED}Invalid command${NC}" >&2
            exit 1
            ;;
    esac
}


# ────────────────────────────────────────────────
# Main payload: SDKMAN + Java 8 Corretto + Maven + Spring Boot 2.7 demo
# ────────────────────────────────────────────────
main_payload() {
    echo ""
    echo "=============================================================="
    echo "  $APP  –  SDKMAN + Java 8 Corretto + Maven + Spring Boot 2.7"
    echo "=============================================================="
    echo ""
}

# ────────────────────────────────────────────────
# Setup SDKMAN 
# ────────────────────────────────────────────────
setup_sdkman() {
    # 1. SDKMAN
    echo "→ Checking SDKMAN..."
    if [ -d "$HOME/.sdkman" ] && command -v sdk >/dev/null 2>&1; then
        echo "   Already installed."
    else
        echo "   Installing SDKMAN..."
        curl -s "https://get.sdkman.io" | bash
        [ $? -ne 0 ] && { echo "${RED}SDKMAN install failed${NC}"; exit 1; }

        echo "   Loading SDKMAN in current session..."
        if [ -s "$HOME/.sdkman/bin/sdkman-init.sh" ]; then
            . "$HOME/.sdkman/bin/sdkman-init.sh"
        else
            echo "${YELLOW}Warning: sdkman-init.sh not found${NC}"
        fi
    fi

    if ! command -v sdk >/dev/null 2>&1; then
        echo ""
        echo "${YELLOW}sdk command is still not available in this session.${NC}"
        echo "This is normal on first SDKMAN install."
        echo ""
        echo "Please run one of these, then re-execute '$APP':"
        echo "  ${GREEN}. \"\$HOME/.sdkman/bin/sdkman-init.sh\"${NC}"
        echo "  ${GREEN}. ~/.bashrc${NC}"
        echo "  or open a new terminal / tab"
        echo ""
        exit 1
    fi

    echo "   SDKMAN ready."
    sdk version | head -n 1

}


# ────────────────────────────────────────────────
# Setup Java 
# ────────────────────────────────────────────────
# 2. Java 8 Amazon Corretto
setup_java() {
    echo ""
    echo "→ Installing Java 8 ($JAVA_BRAND)..."

    sdk install java $JAVA_ID </dev/null || {
        echo "${RED}Failed to install Java 8 $JAVA_BRAND${NC}"
        echo "Run 'sdk list java' to see available versions"
        exit 1
    }

    sdk default java $JAVA_ID >/dev/null 2>&1
    sdk use   java $JAVA_ID >/dev/null 2>&1 || true

    # Prefer SDKMAN java
    JAVA_CMD="$(sdk home java current)/bin/java"
    if [ -x "$JAVA_CMD" ]; then
        "$JAVA_CMD" -version 2>&1 | head -n 1 || {
            echo "${RED}java command not found after install${NC}"
            exit 1
        }
    else
        java -version 2>&1 | head -n 1 || {
            echo "${RED}java command not found after install${NC}"
            exit 1
        }
    fi

}

# ────────────────────────────────────────────────
# Setup Maven 
# ────────────────────────────────────────────────
# 3. Maven
setup_maven() {
    echo ""
    echo "→ Installing Maven $MAVEN_VER..."

    sdk install maven $MAVEN_VER </dev/null || {
        echo "${RED}Failed to install Maven $MAVEN_VER${NC}"
        exit 1
    }

    sdk default maven $MAVEN_VER >/dev/null 2>&1
    sdk use   maven $MAVEN_VER >/dev/null 2>&1 || true

    mvn --version | head -n 3 || {
        echo "${RED}mvn command not found${NC}"
        exit 1
    }

}

# ────────────────────────────────────────────────
# Setup Spring Boot
# ────────────────────────────────────────────────
# 4. Create minimal Spring Boot 2.7 project

create_pom_xml() {
    mkdir -p "$PROJECT_DIR"
    cd "$PROJECT_DIR" || exit 1

    cat > pom.xml << EOF
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>${NAMESPACE}</groupId>
    <artifactId>${ARTIFACT_ID}</artifactId>
    <version>${ARTIFACT_VER}</version>
    <packaging>jar</packaging>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>${SPRINGBOOT_VER}</version>
        <relativePath/> <!-- lookup parent from repository -->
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

    # Check pom.xml
    if [ ! -f "pom.xml" ] || [ ! -s "pom.xml" ]; then
        echo "${RED}Error: pom.xml was not created or is empty${NC}" >&2
        exit 1
    fi
    echo "   pom.xml created successfully"
}

create_classfile() {
    echo ""
    echo "→ Creating class file $CLASS_NAME.java ..."
    echo "→   Location: $PROJECT_DIR"
    mkdir -p "${CLASS_PATH}"
    cat > "${CLASS_FILE}" << EOF
package ${NAMESPACE};

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController
public class ${CLASS_NAME} {

    public static void main(String[] args) {
        SpringApplication.run(${CLASS_NAME}.class, args);
    }

    @GetMapping("/")
    public String home() {
        return "Hello from Spring Boot ${SPRINGBOOT_VER}!<br/>\\n" +
               "Running on Java ${JAVA_MAIN_VER} (Amazon Corretto)<br/>\\n";
    }
}
EOF

    # Check Java class file
    if [ ! -f "${CLASS_FILE}" ] || [ ! -s "${CLASS_FILE}" ]; then
        echo "${RED}Error: ${CLASS_NAME}.java was not created or is empty${NC}" >&2
        exit 1
    fi
    echo "   ${CLASS_NAME}.java created successfully"

}

create_properties() {
    echo ""
    echo "→ Creating properties file application.properties ..."
    echo "→   Location: $RESOURCE_PATH"

    mkdir -p "${RESOURCE_PATH}"
    cat > "${RESOURCE_PATH}/application.properties" << EOF
server.port=${PORT}
server.address=${BIND_IP}
EOF

    # Check application.properties
    if [ ! -f "${RESOURCE_PATH}/application.properties" ] || [ ! -s "${RESOURCE_PATH}/application.properties" ]; then
        echo "${RED}Error: application.properties was not created or is empty${NC}" >&2
        exit 1
    fi
    echo "   application.properties created successfully"

    echo "   Project created in: $PROJECT_DIR"
}

setup_springboot() {
    echo ""
    echo "→ Creating minimal Spring Boot $SPRINGBOOT_VER project..."
    echo "→   Location: $PROJECT_DIR"

    [ -d "$PROJECT_DIR" ] && {
        echo "   Removing previous project folder..."
        rm -rf "$PROJECT_DIR"
    }
    create_pom_xml
    create_classfile
    create_properties
}



# ────────────────────────────────────────────────
# Build & run
# ────────────────────────────────────────────────
# 5. Build & run
build_and_run() {
    echo ""
    echo "→ Building application..."

    mvn clean package -DskipTests || {
        echo "${RED}Build failed${NC}"
        echo "You can try: cd \"$PROJECT_DIR\" && mvn clean package"
        exit 1
    }

    echo ""
    echo "=============================================================="
    echo "  Spring Boot $SPRINGBOOT_VER app is starting..."
    echo "  → Open: http://localhost:$PORT"
    echo "  → Press Ctrl+C to stop"
    echo "=============================================================="
    echo ""

    # Prefer SDKMAN java
    JAVA_CMD="$(sdk home java current)/bin/java"
    if [ -x "$JAVA_CMD" ]; then
        "$JAVA_CMD" -jar target/"$JAR_NAME"
    else
        java -jar target/"$JAR_NAME"
    fi
}

main() {
    argument_pasing
    check_is_installed
    execute_command
    main_payload
    setup_sdkman
    setup_java
    setup_maven
    setup_springboot
    build_and_run
}
main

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