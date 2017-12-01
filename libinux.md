# libinux

## Comparison of libinux vs libposix in HelenOS

```
+-----------------------+    +-----------------------+
| app -> printf()       |    | app -> printf()       |
+-----------------------+    +-----------------------+
| libposix/printf()     |    | musl/printf()         |
+-----------------------+    |     musl/writev()     |
| libc/printf()         |    +-----------------------+
|     IPC ...           |    | libinux/dispatcher()  |
+-----------------------+    +-----------------------+
                             | libc/write()          |
                             |     IPC ...           |
                             +-----------------------+
```

## Building harbours to use musl libc

```shell
#!/bin/sh

MY_DIR="/tmp/harbours-on-musl"

set -o errexit
set -x

if ! python --version 2>&1 | grep -q '^Python 2[.]'; then
    echo "Python 2.x needed" >&2
    exit 1
fi 

mkdir -p "$MY_DIR"
cd "$MY_DIR"

git clone --depth 1 https://github.com/vhotspur/helenos.git
git clone https://github.com/vhotspur/helenos-harbours.git


(
    set -o errexit
    cd helenos
    
    git fetch --depth=100 origin libinux:libinux
    git co libinux
    
    mkdir -p uspace/overlay
)

(
    set -o errexit
    cd helenos-harbours
    git co libinux
)

mkdir build-ia32
(
    set -o errexit
    
    cd build-ia32

    ../helenos-harbours/hsct.sh init "$MY_DIR/helenos" ia32 build
    ../helenos-harbours/hsct.sh install zlib
    ../helenos-harbours/hsct.sh install binutils
)

(
    set -o errexit

    cd helenos
    
    make
    
    ./tools/ew.py
)
```