# sdkman install maven

```
$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
$ sdk install maven 3.9.12

Downloading: maven 3.9.12

In progress...

############################################################################################################################## 100.0%

Installing: maven 3.9.12
Done installing!


Setting maven 3.9.12 as default.
$ echo $PATH
/home/springboot/.sdkman/candidates/maven/current/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
$ cat ~/.sdkman/tmp/hook_post_maven_3.9.12.sh 
#!/bin/bash
#Post Hook: default-zip
function __sdkman_post_installation_hook {
    __sdkman_echo_debug "No Linux 64bit post-install hook found for Maven 3.9.12."
    __sdkman_echo_debug "Moving $binary_input to $zip_output"
    mv -f "$binary_input" "$zip_output"
}$ tree .sdkman/tmp
.sdkman/tmp
├── hook_post_maven_3.9.12.sh
├── maven-3.9.12.headers.tmp
├── maven-3.9.12.zip
└── out

2 directories, 3 files
$ tree .sdkman/var
.sdkman/var
├── candidates
├── delay_upgrade
├── metadata
│   └── maven-3.9.12.headers
├── platform
├── version
└── version_native

2 directories, 6 files
$ ls -lash .sdkman/c
candidates/ contrib/    
$ ls -lash .sdkman/candidates/maven/
total 12K
4.0K drwxrwxr-x 3 springboot springboot 4.0K Mar  8 19:32 .
4.0K drwxrwxr-x 3 springboot springboot 4.0K Mar  8 19:32 ..
4.0K drwxr-xr-x 6 springboot springboot 4.0K Dec 13 09:16 3.9.12
   0 lrwxrwxrwx 1 springboot springboot    6 Mar  8 19:32 current -> 3.9.12
```
```
$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
$ sdk install maven 3.9.12

Downloading: maven 3.9.12

In progress...

############################################################################################################################## 100.0%

Installing: maven 3.9.12
Done installing!


Setting maven 3.9.12 as default.
$ echo $PATH
/home/springboot/.sdkman/candidates/maven/current/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
$ cat ~/.sdkman/tmp/hook_post_maven_3.9.12.sh 
#!/bin/bash
#Post Hook: default-zip
function __sdkman_post_installation_hook {
    __sdkman_echo_debug "No Linux 64bit post-install hook found for Maven 3.9.12."
    __sdkman_echo_debug "Moving $binary_input to $zip_output"
    mv -f "$binary_input" "$zip_output"
}$ tree .sdkman/tmp
.sdkman/tmp
├── hook_post_maven_3.9.12.sh
├── maven-3.9.12.headers.tmp
├── maven-3.9.12.zip
└── out

2 directories, 3 files
$ tree .sdkman/var
.sdkman/var
├── candidates
├── delay_upgrade
├── metadata
│   └── maven-3.9.12.headers
├── platform
├── version
└── version_native

2 directories, 6 files
$ ls -lash .sdkman/c
candidates/ contrib/    
$ ls -lash .sdkman/candidates/maven/
total 12K
4.0K drwxrwxr-x 3 springboot springboot 4.0K Mar  8 19:32 .
4.0K drwxrwxr-x 3 springboot springboot 4.0K Mar  8 19:32 ..
4.0K drwxr-xr-x 6 springboot springboot 4.0K Dec 13 09:16 3.9.12
   0 lrwxrwxrwx 1 springboot springboot    6 Mar  8 19:32 current -> 3.9.12
```