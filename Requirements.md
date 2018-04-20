You will need a fast computer with plenty of RAM and disk space. This
pipeline is very CPU and IO intensive, and will require plenty of
system memory and space for output.

We recommend a modern machine with at least 8 CPU cores and at least 32GB RAM.

The following libraries/headers should be installed on your system to build VNTRseek:

- zlib 
- Perl `DBI` and `DBD::mysql` (required for interacting with a MySQL server)
- MySQL/MariaDB client libraries (required for interacting with a MySQL server)
- A C compiler, either GCC (minimum version 4.1.2) or a compatible version of clang.

The following programs are required for the VNTRseek pipeline to run,
with the minimum version shown:

- MySQL client 5.0.95 or higher (MariaDB also works)
- Perl 5.8.8 or higher
- samtools 1.5 or higher

To install all requirements at once (assuming you are using gcc), copy the correct
command for your system:

### Ubuntu/Debian

Note: Replace `libmysqlclient-dev` with `libmariadbclient-dev` if using MariaDB.

```
sudo apt install cmake build-essential zlib1g-dev libdbi-perl libdbd-mysql-perl libmysqlclient-dev
```

### CentOS/Red Hat/Fedora

Note: Replace with `mysql-devel` with `mariadb-devel` if using MariaDB.

```
sudo yum install cmake gcc perl-DBI perl-DBD-MySQL mysql-devel
```

### Arch Linux (and derivatives)

Note: Arch Linux only uses MariaDB, unless the AUR is enabled.

```
sudo pacman -Sy cmake gcc zlib perl-dbi perl-dbd-mysql libmariadbclient
```

**A MySQL server is required**, but can be hosted on a remote machine.

# Samtools

`samtools` is generally available under the package name `samtools` in all of the above distributions. Be aware, however, that the version of samtools in Ubuntu/Debian or CentOS, etc may be quite old. It is recommended that you download the latest version, either from a supported repository or from [the official website](http://www.htslib.org/download/). In Arch Linux, reasonably up-to-date versions of samtools are available in the AUR.

# MySQL required settings

IMPORTANT: For correct execution, please add these lines to the `[mysqld]` section of your server's my.cnf file and restart the mysql process:

```
innodb_buffer_pool_size=1G
innodb_additional_mem_pool_size=20M
```