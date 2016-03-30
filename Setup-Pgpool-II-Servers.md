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
### ssh key for postgres user
    sudo su - postgres  
    # create the key file  
    ssh-keygen 
    # =============================================================================== 
    #Generating public/private rsa key pair. 
    #Enter file in which to save the key (/home/jsmith/.ssh/id_rsa):[Enter key] 
    #Enter passphrase (empty for no passphrase): [Press enter key] 
    #Enter same passphrase again: [Pess enter key] 
    #Your identification has been saved in /home/jsmith/.ssh/id_rsa.   
    #Your public key has been saved in /home/jsmith/.ssh/id_rsa.pub.  
    #The key fingerprint is:   
    #33:b3:fe:af:95:95:18:11:31:d5:de:96:2f:f2:35:f9 postgres@hostname  
    # ===============================================================================  
    
    #copy the contents of id_rsa.pub in the other hosts to file 'authorized_keys' 
    vim .ssh/authorized_keys  
    chmod 600 .ssh/authorized_keys  
    
    #login from each host to update known_list  
    ssh <FQDN of the target HOST>
### Failover script
    cat > /var/data/pgsql/data/failover.sh <<EOF 
    #!/bin/bash 
    #Failover command for streaming replication.  
    #This script assumes that DB node 0 is primary, and 1 is standby. 
    #  
    #If standby goes down, do nothing. If primary goes down, create a 
    #trigger file so that standby takes over primary node.  
    #  
    #Arguments: $1: failed node id. $2: new master hostname. $3: path to 
    #trigger file. 
    failed_node=$1 
    new_master=$2  
    old_primary=$3 
    trigger_file=$4 
    this_host=`hostname -f` 
 
    #the order must be same with that in postgres.conf 
    cluster=( $db1 $db2 $db3 ) 
    if [ $failed_node = $old_primary ]; then 
         if [ $this_host = $new_master ]; then  
		/bin/touch $trigger_file
	else
		/usr/bin/ssh -T $new_master /bin/touch $trigger_file
	fi
    for i in "${!cluster[@]}"
    do
        if [ $i != $old_primary ] && [ ${cluster[i]} != $new_master ]; then
			if [ ${cluster[i]} = $this_host ]; then
				sed -i "s/${cluster[old_primary]}/$new_master/" /data/pgsql/data/recovery.conf
				/usr/local/pgsql/bin/pg_ctl stop -m fast -D /data/pgsqp/data
				/usr/local/pgsql/bin/pg_ctl start /data/pgsqp/data &
			else
				/usr/bin/ssh -T ${cluster[i]} sed -i "s/${cluster[old_primary]}/$new_master/" /data/pgsql/data/recovery.conf
           		/usr/bin/ssh -T ${cluster[i]} /usr/local/pgsql/bin/pg_ctl stop -m fast -D /data/pgsqp/data
				/usr/local/pgsql/bin/pg_ctl start /data/pgsqp/data &
			fi
           #/usr/local/bin/pcp_attach_node 10 localhost 9898 USER PWD $i #user and pwd is from pcp.conf
        fi
    done
    exit 0
    fi
    EOF
    
    chmod 755 /data/pgsql/data/failover.sh  
