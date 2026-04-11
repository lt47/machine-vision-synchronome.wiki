The steps in this [wiki](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Build-basic-YOCTO-image-for-RaspberryPi) can be followed with the following exceptions:
``` bash
git submodule add -b kirkstone git://git.yoctoproject.org/poky poky
```

- A specific and uniform branch should be added to the submodule commands as seen above. `Kirkstone` was chosen for LTS. 

Additionally, I encountered errors related to the submodules which required the following modifications: 

- In `../poky/meta/recipes-devtools/createrepo-c/createrepo-c.bb`, append this to the bottom of the bitbake recipe to get around python errors. 
```
EXTRA_OECMAKE:append = " -DENABLE_PYTHON=OFF"

EXTRA_OECMAKE:append = " -DENABLE_TESTS=OFF"
```

- In `/poky/meta/recipes-devtools/libcomps/libcomps_0.1.18.bb`, append this to the end of the file to get around unit test errors:
```
EXTRA_OECMAKE += "-DWERROR=OFF"

EXTRA_OEMESON += "-Dtests=false"

BUILD_CFLAGS:append = " -Wno-format-extra-args -Wno-error"

EXTRA_OECMAKE:append = " -DENABLE_TESTS=OFF"
```

- Also take special care to update the locale (UTF-8 and regional settings)