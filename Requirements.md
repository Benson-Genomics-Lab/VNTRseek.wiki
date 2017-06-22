You will need a fast computer with plenty of RAM and disk space. This
pipeline is very CPU and IO intensive, and will require plenty of
system memory and space for output.

We recommend a machine with at least 8 modern CPUs and at least 32GB RAM.

The following programs are required for the VNTRseek pipeline to run,
with the minimum version shown:

- MySQL client 5.0.95 or higher (MariaDB also works)
- Perl 5.8.8 or higher

A MySQL server is required, but can be hosted on a remote machine. On Ubuntu, you will also need to install the package `libmysqlclient-dev` (or `libmariadbclient-dev` if using MariaDB). For Fedora, you will need `mariadb-devel`. 

The Perl **`DBI`** and **`DBD::mysql`** modules are required for interacting
with a MySQL server.

# MySQL required settings

IMPORTANT: For correct execution, please add these lines to the `[mysqld]` section of your server's my.cnf file and restart the mysql process:

```
innodb_buffer_pool_size=1G
innodb_additional_mem_pool_size=20M
```