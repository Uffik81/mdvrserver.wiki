
The Device manager and authorization the Client, uses 6608 TCP port  
Format package:  
$$dc\<size package\>\<data package\>#  
  
from $$dc - marker start package  
\# - marker end package  
\<size package\> - size: 4 char, starting with the leading zero (example: 0001)  
\<data package\> - String, starting with a comma (**,**)   

### Structure the data package  
#### Authorization of client to  server    
Step 1:  
In Server :  
,\<id package\>,V101,\<id device\>,\<not info(empty)\>,\<current date and time\>,  
In client (message OK):  
,\<id package\>,C100,\<id device\>,\<not info(empty)\>,\<current date and time\>,V101,\<id device\>,0,1,2,  
Step 2:


Query primary The Video stream:
In client:


