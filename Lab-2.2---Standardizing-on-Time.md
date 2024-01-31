Standardizing on Time

In a normal configuration of dates in Ubuntu and Rocky Linux looks similar to this:
![image](https://github.com/Brandon-Duffy/SEC-350/assets/97912287/229523f3-4e6d-49dd-a4a2-572456c88cb0)


On rw01, Ubuntu, we want to change the rsyslog.conf file. We comment out the line:

<$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat>

Restart rsyslog with <sudo systemctl restart rsyslog> and run the command again, the information provided changes:
![image](https://github.com/Brandon-Duffy/SEC-350/assets/97912287/d686d8b7-1f8d-4a88-9617-ab7afd3ff22b)

On Log01 - This line is the same to be commented out, complete same steps as above. 

On Web01 - This line is slightly different:
![image](https://github.com/Brandon-Duffy/SEC-350/assets/97912287/352e8dc7-db37-432c-856d-ff337f22bf0f)

Once commented out, restart the machines and the cat command will show more information.