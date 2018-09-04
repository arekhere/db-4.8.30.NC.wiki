
* Build the library and install to our prefix

`sudo apt-get update`

`sudo apt-get -y install build-essential`

`cd`

`git clone git@github.com:arekhere/db-4.8.30.NC.git`

`cd db-4.8.30.NC/build_unix/`

*  Note: Do a static build so that it can be embedded into the executable, instead of having to find a .so at runtime

`../dist/configure --enable-cxx --disable-shared --with-pic --prefix="$(pwd)/db4"`

`make`

* If you do not want a static build

`../dist/configure --enable-cxx` 

`make install`