变量赋值</br>
x=`atq |awk '{print $1}'`</br>
for p in $x; do at -d $p; done</br>
