Welcome to the libecwj2-3.3-builds wiki!

Compile gdal plugin

## gdal >= 3.6

Download the corresponding gdal source, e.g. 3.6.2 for ubuntu 23.04 https://github.com/OSGeo/gdal/releases
```
mkdir Release

ccmake -DGDAL_USE_ECW=ON -DGDAL_ENABLE_DRIVER_ECW_PLUGIN=ON -DGDAL_ENABLE_PLUGINS=ON -DCMAKE_BUILD_TYPE=Release -DECW_INCLUDE_DIR=PATH/TO/libecwj2-3.3-builds/libecwj2-3.3/opt/libecwj2-3.3/include/ ..

make

sudo cp gdalplugins/gdal_ECW_JP2ECW.so /usr/lib/x86_64-linux-gnu/gdalplugins/
```

## gdal < 3.6
Download the corresponding gdal source, e.g. 3.4.1 for ubuntu 22.04 https://github.com/OSGeo/gdal/releases

Unpack and run configure
```
./configure --with-ecw=/usr/local

cd frmts/ecw

EXTRA_CFLAGS=" -fPIC -I/usr/include/gdal" make plugin

The final link will fail but the so file can be created manually

g++  -shared  ecwdataset.o ecwcreatecopy.o jp2userbox.o ecwasyncreader.o -lNCSEcw -lNCSEcwC -lNCSCnet -lNCSUtil -o gdal_ECW_JP2ECW.so 
```

Install the plugin
```
sudo mkdir  /usr/lib/gdalplugins

sudo cp gdal_ECW_JP2ECW.so  /usr/lib/gdalplugins
```