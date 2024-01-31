**Vyos password change: **

`set system login user [username] authentication plaintext-password [password]`

**Configuring SSH Keybased authentication from mgmt01 to log01:**

**On mgmt01, simply enter this command:**

`ssh-keygen`

**Once a key is generated, enter:**

`ssh-copy-id brandon@172.16.50.5`

![image](https://github.com/Brandon-Duffy/SEC-350/assets/97912287/2f4bc481-1255-4b62-8774-cc32246973ef)




**To log authpriv messages on linux systems:** 

We created a new file under /etc/rsyslog.d/sec350-client.conf and entered: 
![image](https://github.com/Brandon-Duffy/SEC-350/assets/97912287/b441a53d-2ac6-4a54-a76e-d7a08209c14e)

This will show us more information about what is failing. 



Forwarding Authentication events from Vyos: 
`set system syslog host [logip] facility authpriv level info`


![image](https://github.com/Brandon-Duffy/SEC-350/assets/97912287/b652f45d-e148-407b-b9c0-0f12332cde12)
