#Use Case

### Build CSV file from network ping
 
 + I run script with target network (option -H), -P (mode ping) and target filename CSV (option -o)
  
        #python nfab.py -H 10.10.10.0/24 -P -o NetworkVlan100
        
     Result : Output file NetworkVlan100.csv with full IP respond ping command
  
 + I run script with input CSV file (NetworkVlan100.csv)
 
        #python nfab.py -i NetworkVlan100.csv -u root -C "hostname"

### I am searching all NFS "/volume1/backup" in the fstab file

 + I search command 
 
        #tail /etc/fstab | grep /volume1/backup
    Result :
    192.168.1.10:/volume1/backup /mnt/backup nfs rw,hard,intr 0 0
    
 + I run my command on my network and log to a file (default filelog nfab.log)
 
        #python nfab.py -H 192.168.1.0/24 -u benoit -C "tail /etc/fstab | grep /volume1/backup"
    Result :
    [192.168.1.12] Executing task 'fabricEnv'
    [192.168.1.12] run: tail /etc/fstab | grep /volume1/backup
    [192.168.1.12] out: 192.168.1.10:/volume1/backup           /mnt/backup     nfs     rw,hard,intr    0       0
    [192.168.1.20] Executing task 'fabricEnv'
    [192.168.1.20] run: tail /etc/fstab | grep /volume1/backup
    [192.168.1.33] Executing task 'fabricEnv'
    [192.168.1.33] run: tail /etc/fstab | grep /volume1/backup
    [192.168.1.33] out: 192.168.1.10:/volume1/Abackup            /mnt/backup     nfs     rw,hard,intr    0       0
    [192.168.1.34] Executing task 'fabricEnv'
    [192.168.1.34] run: tail /etc/fstab | grep /volume1/backup
    
 + In the log file, find the pattern

        #grep /volume1/backup nfab.log
    Result :
    [192.168.1.12] out: 192.168.1.10:/volume1/backup           /mnt/backup     nfs     rw,hard,intr    0       0
    [192.168.1.33] out: 192.168.1.10:/volume1/Abackup            /mnt/backup     nfs     rw,hard,intr    0       0

 + You can create a CSV file for input target IP
 
        #grep /volume1/backup nfab.log | sed -re 's/[[^]*]*//g' | awk '{print $1}' > ip-target-fstab.csv
        
    Result :
    192.168.1.12
    192.168.1.33
    
 + I run script with input CSV file (ip-target-fstab.csv)
 
        #python nfab.py -i ip-target-fstab.csv -u benoit -C "umount /mnt/backup"
 