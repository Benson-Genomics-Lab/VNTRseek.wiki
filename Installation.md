To install the VNTRseek pipeline, download either the binary gzipped
file from our [download page](https://orca.bu.edu/vntrseek/download.php), or download and compile the source
archive by following the directions below.

**Note:** TRF is also required, but is downloaded during installation.
If for some reason the download fails, you can download it manually
from [the TRF homepage](http://tandem.bu.edu/trf/trf407b.linux.download.html)
and save it as **`trf407b-ngs.linux.exe`** in the build directory (see
below).

Installation requires [CMake](http://www.cmake.org/)
(http://www.cmake.org/), at least version 2.8

On Ubuntu, this can be installed using:

```
sudo apt-get install cmake
```

On Red Hat 6/CentOS 6, run (as root):

```
yum install cmake28
```

On Fedora (13 and up), run (as root):

```
yum install cmake
```

On Arch linux, run:

```
pacman -Sy cmake
```

Additionally you will need GCC version 4.1.2 or higher.

To install:

```bash
tar xzvf vntrseekN.NN.tar.gz
cd vntrseekN.NNsrc
mkdir build
cd build
cmake ..     # may be cmake28 on some systems
make install # or sudo make install, if needed
```

Note the space and two dots after "`cmake`".

By default, this will install the pipeline to
**`/usr/local/vntrseekN.NN`** (eg, **`/usr/local/vntrseek1.08`**).

If you would like to choose a different installation prefix, simply run:

```
cmake -DCMAKE_INSTALL_PREFIX=<full path> ..
```

For example, to install to your home directory, **`${HOME}/vntrseekN.NN`**, use:

```
cmake -DCMAKE_INSTALL_PREFIX=${HOME} ..
```

To complete the installation, **copy three hg19 prepared reference 
files into the installation folder** from the **.data.tar.gz** file
(see [downloads page](https://orca.bu.edu/vntrseek/downloads.php)). To use another genome you
will need to prepare data files using TRDB
(https://tandem.bu.edu/cgi-bin/trdb/trdb.exe). Also set the MySQL
credentials in the global `vs.cnf` file (optionally they can be set
using command line options). CREATE DATABASE priviliges must be
granted.

**If you installed this pipeline as root, and are creating an INDIST
file** you may need to run it as root unless you give your user
permission to write to the installation directory.

If you installed to a **non-standard location**, you may need to add
**`/path/to/prefix/bin`** to your **`PATH`** variable (eg, if your
prefix was **`/opt`**, you will need to have **`/opt/bin`** in your
**`PATH`**).

In environments where one central installation is used by a team,
we suggest that the users are all assigned to the same group. Then,
read permissions can be given to the global `vs.cnf` file to members
of that group.

**IMPORTANT:** for correct execution, please add these lines to the
**`[mysqld]`** section of the **`my.cnf`** file and restart the mysql
process:

```
innodb_buffer_pool_size=1G
innodb_additional_mem_pool_size=20M
```