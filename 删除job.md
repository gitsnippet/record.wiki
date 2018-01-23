变量赋值  

x=`atq |awk '{print $1}'`  

for p in $x; do at -d $p; done  
