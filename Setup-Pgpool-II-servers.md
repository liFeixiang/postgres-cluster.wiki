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
