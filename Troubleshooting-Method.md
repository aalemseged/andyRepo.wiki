
  

          ############ Troubleshooting-Method ######
 

Error: Could not request certificate: Connection refused - connect(2) for "puppet" port 8140
 
    
 * It's a very common issue if your master installation did not go successful or you haven't started puppet master.
      * So we have to heck if 8140 port is listening on master.
        
               * netstat -nap | grep 8140



      * If you don't see given port in the output you need to restart puppet master. If you're unable to restart or after 
      restarting master if you don't get the port alive that denotes something got broken while installing puppet master. You can check the log for 
     troubleshooting or in the long run go for fresh installation. 
       
      *  Issue was in new version of puppet we have to run enable the puppet server. Only starting the puppet server & services will not work 
        we have to enable the server as well. Following command is for starting the server :
 
               * puppet resource service puppetserver ensure=running


     * This command is to enable the server. 
 
               *  puppet resource service puppetserver enable=true




Error: ping: sendmsg: Operation not permitted
