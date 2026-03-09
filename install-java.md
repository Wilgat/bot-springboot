# sdkman install java
When you run:

```bash
sdk install java 8.0.472-amzn
```

SDKMAN! performs a multi-step process to download, prepare, install, and activate the selected Java distribution. Below is a detailed breakdown of **exactly what happens**, based on your output, the visible files, and how SDKMAN! internally works (pure Bash function dispatching → core command scripts → hooks & symlinks).

### 1. **Command parsing & validation** (inside the `sdk` Bash function)

- You type `sdk install java 8.0.472-amzn`
- The `sdk` function (the one you saw with `type sdk`) receives:
  - `$1` = "install"
  - `$2` = "java" (candidate name)
  - `$3` = "8.0.472-amzn" (version/identifier)
- It checks:
  - Candidate cache is fresh (unless offline)
  - "java" is a valid candidate
  - "8.0.472-amzn" exists in available versions (fetched from metadata or API)
- If everything is ok → dispatches to internal function `__sdk_install` (defined in `~/.sdkman/src/sdkman-install.sh`)

### 2. **Download phase**

```text
Downloading: java 8.0.472-amzn
In progress...
############################################################################################################################## 100.0%
```

- SDKMAN! determines the correct download URL for Amazon Corretto 8.0.472 (from its backend metadata or hardcoded patterns per vendor).
- Uses `curl` (with progress bar) to download the archive → saved temporarily as:
  ```
  ~/.sdkman/tmp/java-8.0.472-amzn.zip
  ```
- Also creates a small metadata file:
  ```
  ~/.sdkman/var/metadata/java-8.0.472-amzn.headers   (HTTP headers, for caching/validation)
  ```

### 3. **Post-download validation & repackaging hook** (the most interesting part in your case)

```text
Repackaging Java 8.0.472-amzn...
Done repackaging...
```

SDKMAN! has a **pluggable post-download hook system** for certain candidates (especially Java distributions).

- For many Java vendors (including Corretto, Temurin, Zulu, etc.), the downloaded archive is a **.tar.gz** or .zip containing the JDK.
- But SDKMAN! **standardizes** everything to **.zip** format internally (for easier handling across platforms).
- So it runs a **post-install hook script** specific to the distribution/platform.

In your case:

- Hook file created temporarily:
  ```
  ~/.sdkman/tmp/hook_post_java_8.0.472-amzn.sh
  ```
- This script is **generated / copied** by SDKMAN! based on the candidate + version + OS.
- Content (as you showed) is the **linux-java-tarball** hook:
  - Validates the downloaded file is a valid tar.gz (`tar tzf` test)
  - Extracts it to a temp work dir (`~/.sdkman/tmp/out`)
  - Re-packages (zips) the extracted content → creates the final .zip that will be used for installation
  - Cleans up the original download + temp extract dir

Why repackage?

- Some vendors ship .tar.gz, some .zip, some with extra wrappers.
- SDKMAN! wants a consistent .zip format inside `~/.sdkman/candidates/java/<version>`.
- Allows stripping unwanted files, fixing permissions, or applying small patches per vendor/platform.
- In older versions or certain vendors this step is more visible; for some modern ones it's silent/fast.

After repackaging:

- Original downloaded .zip is deleted (or moved).
- Temp extract dir (`out/`) is removed.
- Clean .zip is ready for install.

### 4. **Installation phase**

```text
Installing: java 8.0.472-amzn
Done installing!
```

- Unzips the prepared .zip into:
  ```
  ~/.sdkman/candidates/java/8.0.472-amzn/
  ```
  → This creates the full JDK directory structure (bin/, lib/, jre/, conf/, etc.)

- No files are placed outside `~/.sdkman/candidates/` → isolated & safe.

### 5. **Setting as default** (because you didn't pass `--no-default` or answer no)

```text
Setting java 8.0.472-amzn as default.
```

- Updates the symbolic link:
  ```
  ~/.sdkman/candidates/java/current → 8.0.472-amzn
  ```

  (You saw: `lrwxrwxrwx ... current -> 8.0.472-amzn`)

- This symlink is what most SDKMAN! users rely on for the "default" Java.

### 6. **Environment / PATH modification**

Before install:

```
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
```

After:

```
/home/springboot/.sdkman/candidates/java/current/bin:/usr/local/sbin:...
```

- The `sdk` function (when sourcing `sdkman-init.sh`) prepends:
  ```
  export PATH="$SDKMAN_DIR/candidates/java/current/bin:$PATH"
  ```
  (and similarly sets `JAVA_HOME="$SDKMAN_DIR/candidates/java/current"`)

- This happens **in every new shell** (or current shell after sourcing again).
- Because you set it as default → `current` now points to the new version → `java`, `javac`, etc. resolve to the new one.

Verify:

```bash
which java          → .../current/bin/java
java -version       → shows Corretto 8u472
readlink -f $(which java)   → .../8.0.472-amzn/bin/java
```

### 7. **Other side effects & cleanup**

- **Temp files left** (in your case not fully cleaned?):
  ```
  .sdkman/tmp/
  ├── hook_post_java_8.0.472-amzn.sh     ← hook script
  ├── java-8.0.472-amzn.headers.tmp      ← probably renamed headers
  ├── java-8.0.472-amzn.zip              ← possibly the repackaged one or leftover
  └── out                                ← should be deleted, but empty dir remained
  ```
  → Normal to have some artifacts; you can safely `sdk flush tmp` to clean.

- **Metadata updated**:
  ```
  .sdkman/var/metadata/java-8.0.472-amzn.headers
  ```
  → Used for future caching / offline mode.

- No changes to system Java (if any existed in /usr/lib/jvm or elsewhere).

### Summary – step-by-step timeline

1. Parse → validate candidate/version
2. Download → save to `~/.sdkman/tmp/java-...zip`
3. Run post-download hook → validate .tar.gz → extract → re-zip → clean originals
4. Unzip prepared archive → `~/.sdkman/candidates/java/8.0.472-amzn/`
5. Update symlink → `current → 8.0.472-amzn`
6. Prepend to `$PATH` and set `$JAVA_HOME` (via shell init)
7. Show success + version info

Everything is **contained in `~/.sdkman`** — no system pollution.

You can list installed versions with `sdk list java` (installed ones marked with `*`), switch with `sdk use java 8.0.472-amzn` (current shell only), or remove with `sdk uninstall java 8.0.472-amzn`.

If you'd like to see what happens during `sdk use` (no download, just symlink + env change) or `sdk default`, let me know!

```
$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
$ sdk install java 8.0.472-amzn

Downloading: java 8.0.472-amzn

In progress...

############################################################################################################################## 100.0%

Repackaging Java 8.0.472-amzn...

Done repackaging...

Installing: java 8.0.472-amzn
Done installing!


Setting java 8.0.472-amzn as default.
$ echo $PATH
/home/springboot/.sdkman/candidates/java/current/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
$ java -version
openjdk version "1.8.0_472"
OpenJDK Runtime Environment Corretto-8.472.08.1 (build 1.8.0_472-b08)
OpenJDK 64-Bit Server VM Corretto-8.472.08.1 (build 25.472-b08, mixed mode)
$ which java
/home/springboot/.sdkman/candidates/java/current/bin/java
$ ls -lash /home/springboot/.sdkman/candidates/java/current
0 lrwxrwxrwx 1 springboot springboot 12 Mar  8 19:23 /home/springboot/.sdkman/candidates/java/current -> 8.0.472-amzn
$ tree .sdkman/tmp
.sdkman/tmp
├── hook_post_java_8.0.472-amzn.sh
├── java-8.0.472-amzn.headers.tmp
├── java-8.0.472-amzn.zip
└── out

2 directories, 3 files
$ tree .sdkman/var
.sdkman/var
├── candidates
├── delay_upgrade
├── metadata
│   └── java-8.0.472-amzn.headers
├── platform
├── version
└── version_native

$ grep -r 8.0.472 2>/dev/null
tmp/hook_post_java_8.0.472-amzn.sh:    __sdkman_echo_debug "A Linux 64bit post-install hook was found for Java 8.0.472-amzn."
tmp/hook_post_java_8.0.472-amzn.sh:    echo "Repackaging Java 8.0.472-amzn..."
tmp/hook_post_java_8.0.472-amzn.sh:        echo "Can not install java 8.0.472-amzn at this time..."

$ cat ~/.sdkman/tmp/hook_post_java_8.0.472-amzn.sh 
#!/bin/bash
#Post Hook: linux-java-tarball
function __sdkman_post_installation_hook {
    __sdkman_echo_debug "A Linux 64bit post-install hook was found for Java 8.0.472-amzn."

    __sdkman_validate_binary_input "$binary_input" || return 1

    local present_dir="$(pwd)"
    local work_dir="${SDKMAN_DIR}/tmp/out"

    echo ""
    echo "Repackaging Java 8.0.472-amzn..."

    mkdir -p "$work_dir"
    /usr/bin/env tar zxf "$binary_input" -C "$work_dir"

    cd "$work_dir"
    /usr/bin/env zip -qyr "$zip_output" .
    cd "$present_dir"

    echo ""
    echo "Done repackaging..."

    __sdkman_echo_debug "Cleaning up residual files..."
    rm -f "$binary_input"
    rm -rf "$work_dir"
}

function __sdkman_validate_binary_input {
    if ! tar tzf "$1" &> /dev/null; then
        echo "Download has failed, aborting!"
        echo ""
        echo "Can not install java 8.0.472-amzn at this time..."
        return 1
    fi
}

```