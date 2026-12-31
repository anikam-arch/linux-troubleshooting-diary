#502 Bad Gateway on Nginx reverse proxy


## Problem
The Website on port 8081 showed Bad Gateway.


##checks
1.systemctl status nginx (is nginx running)
2.ss -tln (is anything listening on port 8000)


## cause 
Nginx was running, but the backend app port on 8000 was not.


#fix
Started the backend app again.


## Result
curl -I http://localhost: returned 200 OK.

