表达式赋值给变量，循环  

    x=`atq |awk '{print }'` 
    for p in $x; do at -d $p; done
