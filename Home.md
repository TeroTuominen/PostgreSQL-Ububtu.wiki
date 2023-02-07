Install

...
Postgres@UbuntuDB:~$ sudo apt-get install postgresql-server-dev-15
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following NEW packages will be installed:
  postgresql-server-dev-15
0 upgraded, 1 newly installed, 0 to remove and 25 not upgraded.
Need to get 1 134 kB of archives.
After this operation, 6 937 kB of additional disk space will be used.
Get:1 http://apt.postgresql.org/pub/repos/apt jammy-pgdg/main amd64 postgresql-server-dev-15 amd64 15.1-1.pgdg22.04+1 [1 134 kB]
Fetched 1 134 kB in 0s (2 324 kB/s)              
N: Ignoring file 'pgdg.listwget' in directory '/etc/apt/sources.list.d/' as it has an invalid filename extension
Selecting previously unselected package postgresql-server-dev-15.
(Reading database ... 201174 files and directories currently installed.)
Preparing to unpack .../postgresql-server-dev-15_15.1-1.pgdg22.04+1_amd64.deb ...
Unpacking postgresql-server-dev-15 (15.1-1.pgdg22.04+1) ...
Setting up postgresql-server-dev-15 (15.1-1.pgdg22.04+1) ...
N: Ignoring file 'pgdg.listwget' in directory '/etc/apt/sources.list.d/' as it has an invalid filename extension
postgres@UbuntuDB:~$ dpkg -l |grep postgres
ii  postgresql                                 15+246.pgdg22.04+1                      all          object-relational SQL database (supported version)
ii  postgresql-15                              15.1-1.pgdg22.04+1                      amd64        The World's Most Advanced Open Source Relational Database
ii  postgresql-client-15                       15.1-1.pgdg22.04+1                      amd64        front-end programs for PostgreSQL 15
ii  postgresql-client-common                   246.pgdg22.04+1                         all          manager for multiple PostgreSQL client versions
ii  postgresql-common                          246.pgdg22.04+1                         all          PostgreSQL database-cluster manager
ii  postgresql-server-dev-15                   15.1-1.pgdg22.04+1                      amd64        development files for PostgreSQL 15 server-side programming
...

## postgresql.conf
...

listen_addresses = '*'		# what IP address(es) to listen on;
					# comma-separated list of addresses;
					# defaults to 'localhost'; use '*' for all
					# (change requires restart)
port = 5432				# (change requires restart)
max_connections = 100			# (change requires restart)
superuser_reserved_connections = 3	# (change requires restart)

## pg_hba.conf
# Allow connections from local area network(intranet VMnet 2)
host    all             all             192.168.192.0/24        scram-sha-256
