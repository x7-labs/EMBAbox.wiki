Welcome to the EMBAbox wiki!

https://www.armbian.com/banana-pi-pro/
wget https://redirect.armbian.com/bananapipro/Bullseye_current

time sudo ./emba.sh -c -g -x -t -f /vagrant/Firmware/Armbian/firmware/Bullseye_current -l /vagrant/Firmware/Armbian/firmware/Bullseye_current_log

@@ -272,6 +272,7 @@ main()
   export YARA=1
 
   export MAX_EXT_SPACE=11000     # a useful value, could be adjusted if you deal with very big firmware images
+  export MAX_EXT_SPACE=1     # a useful value, could be adjusted if you deal with very big firmware images
   export LOG_DIR="$INVOCATION_PATH""/logs"
   export TMP_DIR="$LOG_DIR""/tmp"
   export MAIN_LOG_FILE="emba.log"



```
[*] Tue May 24 20:44:13 EDT 2022 - F50_base_aggregator finished                                                                                                                                                     
                                                                                                                                                                                                                    
[!] Test ended on Tue May 24 20:44:13 EDT 2022 and took about 09:54:34                                                                                                                                              
                                                                                                                                                                                                                    
[*] EMBA finished analysis in docker container.                                                                                                                                                                     
                                                                                                                                                                                                                    
[*] Firmware tested: /vagrant/Firmware/Armbian/firmware/Bullseye_current                                                                                                                                            
[*] Log directory: /vagrant/Firmware/Armbian/firmware/Bullseye_current_log3                                                                                                                                         
                                                                                                                                                                                                                    
real    35695.30s                                                                                                                                                                                                   
user    88.83s                                                                                                                                                                                                      
sys     238.37s                                                                                                                                                                                                     
cpu     0%             
```

No much found .. extract xz.. try again