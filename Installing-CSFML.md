Linux
-----

[Build SFML and CSFML on Linux](http://blaxpirit.com/blog/12/build-sfml-and-csfml-on-linux.html)

If you don't want to install the libraries globally, you will need the following script `run.sh` to run your project.

```bash
#!/bin/bash

cd $(dirname $0)

SFML_LIB=$(realpath "path/to/SFML/lib")
CSFML_LIB=$(realpath "path/to/CSFML/lib")

F=${1%.*}

LD_LIBRARY_PATH="$SFML_LIB:$CSFML_LIB" nim c --verbosity:0 $F.nim &&
LD_LIBRARY_PATH="$SFML_LIB:$CSFML_LIB" ./$F
```

Use it like: `./run.sh program.nim`

Windows
-------

**Untested.** [Download CSFML](http://www.sfml-dev.org/download/csfml/) and put the DLLs in the folder with the executable. You probably don't need to also download SFML.