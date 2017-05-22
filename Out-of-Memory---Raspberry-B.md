* free -lm

high should be 0 (in Mb)


* sysctl vm.panic_on_oom=1  
* sysctl kernel.panic=3  
* sudo sh -c 'echo "vm.panic_on_oom=1" >> /etc/sysctl.conf'  
* sudo sh -c 'echo "kernel.panic=3" >> /etc/sysctl.conf'  
Para que el sistema se reinicie en caso de falta de memoria

* sysctl -a | grep "vm\."  
Check variables de vm

*nohub vmstat -SM 600 700 > memoryusage.out &  
Save memory usage during 5 days every 600 seconds
