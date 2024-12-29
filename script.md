#! /bin/bash

while true;do
sleep 600

ARC=$(uname -a)
PCPU=$(grep "physical id" /proc/cpuinfo | sort -u | wc -l)
VCPU=$(nproc)
RAM=$(free -m | awk '/Mem:/ {printf "%d/%dMB (%.2f%%)\n", $3, $2, ($3/$2)*100}')
DISK=$(df -BM --total | awk '/^total/ {printf "%d/%dGb (%s)\n", $3, $2/1024, $5}')
CPL=$(top -bn1 | grep '^%Cpu' | awk '{printf("%.1f%%\n", $2 + $4)}')
LBOOT=$(who -b | awk '{print $3 " " $4}'
LVM=$(if [ $(lsblk | grep "lvm" | wc -l) -eq 0 ]; then echo no; else echo yes; fi)
CNECTD=$(ss -Ht state established | wc -l)
LOG=$(users | wc -w)
NETWRC=$(ip link show | grep "ether" | awk '{print $2}')
COMS=$(journalctl _COMM=sudo | grep COMMAND | wc -l)
wall "  #Architecture	 : $ARC
	#CPU physical	 : $PCPU
	#vCPU        	 : $VCPU
	#Memory Usage	 : $RAM
	#Disk Usage  	 : $DISK
	#CPU load    	 : $CPL
	#Last boot   	 : $LBOOT
	#LVM use	 : $LVM
	#Connections TCP: $CNECTD ESTABLISHED
	#User log	 : $LOG
	#Network	 : $NETWRC
	#Sudo		 : $COMS"
done
