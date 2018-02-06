

    cp -r /etc/apache2  /tmp/apache2    
    function read_dir(){
    if [ -z $2  ]
    then 
        num=0
    else
        num=$2
    fi
    for file in `ls $1`
    do
        if [ -d $1"/"$file ]  
        then
            read_dir  $1"/"$file   $num
        else
            sed -i '/^$/'d  $1/$file  
            sed -i '/^#/'d  $1/$file
            sed -i '/\t#/'d   $1/$file 
        fi
    done
    }

    read_dir  "/tmp/apache2"
