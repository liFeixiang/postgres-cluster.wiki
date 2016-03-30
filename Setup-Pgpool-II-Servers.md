## Background
> postgres nodes: db1,db2,db3  
> install pgpool-II in same servers of postgresql

## Install
### Install from source
    #get source from http://pgpool.net/mediawiki/index.php/Downloads  
    sudo su -
    export Ver=3.x
    tar zvfx pgpool-II-$Ver.tar.gz 
    cd  pgpool-II-$Ver 
    ./configure --prefix=/usr/local/pgpool-$Ver  
    make 
    make install 
### Add template
    sudo su - postgres  
    cd pgpool-II-$Ver/src/sql  
    psql -f insert_lock.sql template1 -U postgres 
    cd pgpool-regclass 
    psql -f pgpool-regclass.sql template1  
    cd ../pgpool-recovery 
    psql -f pgpool-recovery.sql template1 
## Configure
### Initialize
    sudo su - 
    cp /usr/local/etc/pgpool.conf.sample-master-slave /usr/local/etc/pgpool.conf 
    chown postgres /usr/local/etc/pgpool.conf 
    cp /usr/local/etc/pcp.conf.sample /usr/local/etc/pcp.conf 
    chown postgres /usr/local/etc/pcp.conf 
    
    pg_md5 postgres  #==> set password  
    cat> /usr/local/etc/pcp.conf <<EOF 
    postgres:<encrypted password> 
    EOF 
    
    mkdir /var/run/pgpool  
    chown postgres /var/run/pgpool  
 
    touch /var/log/pgsql/pgpool.log 
    chown postgres /var/log/pgsql/pgpool.log  
    touch /usr/local/etc/pool_passwd  
    chown postgres /usr/local/etc/pool_passwd 
### Config file
    cat > /usr/local/etc/pgpool.conf <<EOF 
    listen_address = '*'  
    port = 5989   
 
    backend_hostname0 = '${db1}' # fdqn of postgres cluster host  
    backend_port0 = 5432 
    backend_weight0 = 1 
    backend_data_directory0 = '/var/data/pgsql/data' 
    backend_flag0 = 'ALLOW_TO_FAILOVER' 
 
    backend_hostname1 = '${db2}' 
    backend_port1 = 5432 
    backend_weight1 = 1  
    backend_data_directory1 = '/var/data/pgsql/data' 
    backend_flag1 = 'ALLOW_TO_FAILOVER' 

    backend_hostname2 = '${db3}' 
    backend_port2 = 5432  
    backend_weight2 = 1  
    backend_data_directory2 = '/var/data/pgsql/data' 
    backend_flag2 = 'ALLOW_TO_FAILOVER' 

    master_slave_mode = on  
    master_slave_sub_mode = 'stream'   
    sr_check_user = 'postgres' 
    sr_check_password = 'postgres' 
    failover_command = '/var/data/pgsql/data/failover.sh %d %H %P /tmp/trigger_file' 

    insert_lock = on 
    health_check_period = 15  
    health_check_timeout = 5 
    health_check_user = 'postgres' 
    health_check_password = 'postgres' 
    health_check_max_retries = 2  
    health_check_retry_delay = 5  

    use_watchdog = on  
    wd_hostname = '`hostname -f`'  
    clear_memqcache_on_escalation = off 
    heartbeat_destination0 = '${db2}' 
    heartbeat_destination1 = '${db3}' 

    other_pgpool_hostname0 = '${db2}' 
    other_pgpool_port0 = 5989  
    other_wd_port0 = 9000  
    other_pgpool_hostname1 = '${db3}'  
    other_pgpool_port1 = 5989  
    other_wd_port1 = 9000  
 
EOF
