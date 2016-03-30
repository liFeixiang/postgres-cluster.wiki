## Background
> master: node1, slave: node2,node3 

## Install
> in all nodes

### install from source
     export Ver=9.5.x  
     #get source from http://www.postgresql.org/download/  
     tar zxvf postgresql-$Ver.tar.gz 
     cd postgresql-$Ver  
     ./configure  
     make 
     make install 

### initialize
     adduser postgres
     cat > /home/postgres/.bashrc <<EOF
     export PATH=/usr/local/pgsql/bin:$PATH
     EOF

     mkdir -p /var/data/pgsql/data
     chown -R postgres /var/data/pgsql/data
     mkdir /var/log/pgsql
     chown -R postgres /var/log/pgsql
     ln -s /mnt/nfs/volume/postgres /var/data/pgsql/archive
     
## configure
> in node1

    su - postgres
    initdb -D /var/data/pgsql/data --encoding=SQL_ASCII --no-locale

### access control
    cat > /var/data/pgsql/data/pg_hba.conf <<EOF
    local all postgres peer
    host all postgres ${node1} password
    host all postgres ${node2} password
    host all postgres ${node3} password
 
    local replication postgres peer
    host replication postgres ${node1} password
    host replication postgres ${node2} password
    host replication postgres ${node3} password
    EOF

### db config
    cat > /var/data/pgsql/data/postgresql.conf <<EOF
    external_pid_file = '/var/run/pgsql.pid'
    listen_addresses = '${node1},${node2},${node3}'
    port = 5432
    max_connections = 200
    work_mem = 8MB
    wal_level = hot_standby
    max_wal_senders = 3     #==> the number of the slave nodes
    wal_keep_segments = 5
    hot_standby = on
    archive_mode = on
    archive_command = 'gzip < %p > /var/data/pgsql/archive/%f'
    logging_collector = on
    log_directory = '/var/log/pgsql'
    log_filename = 'pgsql-%Y-%m-%d.log'
    log_truncate_on_rotation = on
    log_rotation_age = 1d
    log_rotation_size = 1MB
    log_line_prefix = '%t %u %d %r'
    log_connections = on
    log_disconnections = on
    log_hostname = on
    log_statement = 'mod'
    pgpool.pg_ctl = '/usr/local/pgsql/bin/pg_ctl' 

    shared_buffers= 1024MB  
    checkpoint_segments= 10 
    wal_buffers=16MB 
    effective_cache_size = 2048MB
    EOF
### start service    
    pg_ctl start -D /var/data/pgsql/data  
    psql
    >>> alter role postgres with password 'postgres';
    >>> exit 

    cd /var/data/pgsql  
    #copy data to slave nodes
    psql -c "select pg_start_backup('base_backup');"  
    tar -cvf base_backup.tar --exclude=pg_xlog --exclude=postmaster.pid data/  
    psql -c "select pg_stop_backup();"  
    scp base_backup.tar ${node1}:~
    scp base_backup.tar ${node2}:~ 

>in node2, node3

### init slave node
    su - postgres 
    tar xvf ~/base_backup.tar -C /var/data/pgsql 
    cd /var/data/pgsql 
    mkdir data/pg_xlog 

    cat > data/recovery.conf <<EOF
    standby_mode = 'on'
    primary_conninfo = 'host=${node1} port=5432 user=postgres password=postgres'
    restore_command = 'gunzip < /var/data/pgsql/archive/%f > %p'
    recovery_target_timeline='latest'
    trigger_file = '/tmp/trigger_file'
    EOF
    
    pg_ctl start -D /var/data/pgsql/data