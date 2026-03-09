# sdkman insall ant

When you run:

```bash
sdk install ant 1.10.14
```

SDKMAN! executes a very straightforward installation process for **Apache Ant**, similar to Maven but even simpler (no repackaging, no complex post-processing). Ant is distributed as a clean binary `.zip` archive from Apache, so SDKMAN! applies its **minimal "default-zip" handling**.

Here's a detailed step-by-step breakdown of what happens, based on your output, file structure, and SDKMAN!'s internal logic.

### 1. Command parsing & validation (inside the `sdk` Bash function)

- The `sdk` function (loaded from `sdkman-init.sh`) receives:
  - `$1` = "install"
  - `$2` = "ant" (candidate name)
  - `$3` = "1.10.14" (version identifier)
- It checks:
  - "ant" is a supported candidate (yes — see sdkman.io/sdks)
  - "1.10.14" is available in the current metadata/cache
  - Not already installed at that exact version
- If valid → calls the internal `__sdk_install` function (from `~/.sdkman/src/sdkman-install.sh`)

### 2. Download phase

```text
Downloading: ant 1.10.14
In progress...
############################################################################################################################## 100.0%
```

- SDKMAN! resolves the download URL from its backend metadata/API (typically something like):
  ```
  https://archive.apache.org/dist/ant/binaries/apache-ant-1.10.14-bin.zip
  ```
  (or a current mirror via Apache's download redirector)
- Downloads the official **apache-ant-1.10.14-bin.zip** (~4–5 MB) using `curl` with progress bar.
- Saves it temporarily to:
  ```
  ~/.sdkman/tmp/ant-1.10.14.zip
  ```
- Also saves HTTP response headers (for ETag/Last-Modified caching and future validation):
  ```
  ~/.sdkman/var/metadata/ant-1.10.14.headers.tmp   (later used/renamed to .headers)
  ```

### 3. Post-download hook (minimal — "default-zip")

```text
Installing: ant 1.10.14
Done installing!
```

No output about "Repackaging" → because Ant doesn't need it.

- SDKMAN! generates/copies a post-install hook script:
  ```
  ~/.sdkman/tmp/hook_post_ant_1.10.14.sh
  ```
- Content (exactly as you showed):

  ```bash
  #!/bin/bash
  #Post Hook: default-zip
  function __sdkman_post_installation_hook {
      __sdkman_echo_debug "No Linux 64bit post-install hook found for Ant 1.10.14."
      __sdkman_echo_debug "Moving $binary_input to $zip_output"
      mv -f "$binary_input" "$zip_output"
  }
  ```

- What it does:
  - Logs a debug message → no special platform-specific or candidate-specific hook exists for Ant 1.10.14 on Linux
  - Simply **moves/renames** the downloaded file (`$binary_input` = `ant-1.10.14.zip`) to the expected internal name (`$zip_output`)
  - No extraction here, no validation beyond what curl already did, no file stripping or permission fixes — Ant's zip is already perfect for direct use.

After the hook runs → the zip is ready in `tmp/` (or sometimes moved to an archives/ folder for caching).

### 4. Installation / extraction phase

- Unzips the prepared `.zip` directly into:
  ```
  ~/.sdkman/candidates/ant/1.10.14/
  ```

- Typical extracted structure (Apache Ant standard layout):
  ```
  ~/.sdkman/candidates/ant/1.10.14/
  ├── bin/               ← ant, antRun, runant.py, etc. (shell scripts + ant.bat for Windows)
  ├── etc/               ← ant.properties, changelog.xml
  ├── lib/               ← ant.jar, ant-launcher.jar + optional libraries
  └── NOTICE, LICENSE, README, manual/ (docs), ...
  ```

- Everything is self-contained — no need for extra symlinks or wrappers inside the version dir.

### 5. Setting as default

```text
Setting ant 1.10.14 as default.
```

- Creates / updates a symbolic link:
  ```
  ~/.sdkman/candidates/ant/current → 1.10.14
  ```

- This symlink is what SDKMAN! uses for the "active" / default Ant version.

### 6. Environment / PATH modification

Before install:

```
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
```

After:

```
/home/springboot/.sdkman/candidates/ant/current/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
```

- When you source `sdkman-init.sh` (automatically in new shells via `.bashrc`/`.zshrc`), SDKMAN! prepends:
  ```bash
  export PATH="$SDKMAN_DIR/candidates/ant/current/bin:$PATH"
  ```
  (It may also set `ANT_HOME="$SDKMAN_DIR/candidates/ant/current"` in some configurations, but it's not strictly required for Ant.)

- This takes effect in the current shell (or new ones) → `ant` now resolves to:
  ```
  ~/.sdkman/candidates/ant/current/bin/ant
  ```

### 7. Why `ant -version` fails with "We cannot run Java"

```text
We cannot run Java, please ensure you have Java installed.
  We have tried to execute java but failed.
If you have installed Java in a unusual place you can set JAVA_HOME
to the directory containing the Java installation.
```

This is **normal and expected** — it's **not** an SDKMAN! issue.

- Apache Ant is a **Java-based tool** → it requires a working Java runtime (JDK/JRE) on the PATH or via `JAVA_HOME`.
- In your shell at that moment:
  - No Java version is active via SDKMAN! (no `java/current/bin` prepended to PATH)
  - No system Java (or it's not found)
  - `JAVA_HOME` is probably unset or points nowhere useful

Fix (choose one):

```bash
# Option 1: Activate a Java version via SDKMAN! (recommended)
sdk install java 17.0.12-tem          # or any version you want
sdk default java 17.0.12-tem          # make it default for future shells
# then open new terminal or source ~/.sdkman/bin/sdkman-init.sh

# Option 2: Just for current shell
sdk use java 17.0.12-tem

# After that ant -version should work:
Apache Ant(TM) version 1.10.14 compiled on August 16 2023
```

### 8. Leftover files & cleanup

Your `tree` shows typical temporary artifacts:

```
.sdkman/tmp/
├── ant-1.10.14.headers.tmp     ← HTTP headers
├── ant-1.10.14.zip             ← downloaded archive (kept for caching/reinstall)
├── hook_post_ant_1.10.14.sh    ← generated hook script
└── out                         ← empty dir (leftover from hook logic, even if unused)

.sdkman/var/
└── metadata/
    └── ant-1.10.14.headers     ← cached headers for offline/fast checks
```

- Safe to clean:
  ```bash
  sdk flush tmp
  # or manually: rm -rf ~/.sdkman/tmp/*
  ```

### Summary – comparison to previous installs

| Aspect               | Ant 1.10.14                          | Maven 3.9.12                        | Java (e.g. Corretto 8)              |
|----------------------|--------------------------------------|-------------------------------------|-------------------------------------|
| Download             | apache-ant-...-bin.zip (~4 MB)       | apache-maven-...-bin.zip            | vendor-specific zip/tar.gz          |
| Post-hook            | `default-zip` → just move            | `default-zip` → just move           | Often repackage/extract → zip       |
| Extraction           | Direct unzip to version dir          | Direct unzip                        | After possible repackaging          |
| PATH addition        | `.../ant/current/bin`                | `.../maven/current/bin`             | `.../java/current/bin` + JAVA_HOME  |
| Extra requirements   | Needs Java runtime                   | Needs Java                          | Is the Java runtime                 |
| Tmp artifacts        | Hook + zip + headers + out/          | Same                                | Hook + zip + headers + sometimes more |

Ant is one of the simplest candidates in SDKMAN! — no bells and whistles.

You can now use multiple Ant versions side-by-side, switch with `sdk use ant 1.10.14`, list with `sdk list ant`, or remove with `sdk uninstall ant 1.10.14`.

Let me know if you want to see how to properly activate Java + Ant together or compare with Gradle!

```
$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
springboot@user-GemiBook-XPro:~$ sdk install ant 1.10.14

Downloading: ant 1.10.14

In progress...

############################################################################################################################## 100.0%

Installing: ant 1.10.14
Done installing!


Setting ant 1.10.14 as default.
springboot@user-GemiBook-XPro:~$ echo $PATH
/home/springboot/.sdkman/candidates/ant/current/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
springboot@user-GemiBook-XPro:~$ tree .sdkman/tmp/
.sdkman/tmp/
├── ant-1.10.14.headers.tmp
├── ant-1.10.14.zip
├── hook_post_ant_1.10.14.sh
└── out

2 directories, 3 files
springboot@user-GemiBook-XPro:~$ tree .sdkman/var
.sdkman/var
├── candidates
├── delay_upgrade
├── metadata
│   └── ant-1.10.14.headers
├── platform
├── version
└── version_native

2 directories, 6 files
springboot@user-GemiBook-XPro:~$ cat .sdkman/tmp/hook_post_ant_1.10.14.sh 
#!/bin/bash
#Post Hook: default-zip
function __sdkman_post_installation_hook {
    __sdkman_echo_debug "No Linux 64bit post-install hook found for Ant 1.10.14."
    __sdkman_echo_debug "Moving $binary_input to $zip_output"
    mv -f "$binary_input" "$zip_output"
}springboot@user-GemiBook-XPro:~$ ant -version
We cannot run Java, please ensure you have Java installed.
  We have tried to execute java but failed.
If you have installed Java in a unusual place you can set JAVA_HOME
to the directory containing the Java installation.
```