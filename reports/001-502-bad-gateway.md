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

## key output 
---
HTTP/1.1 502 Bad Gateway
Active: active (running)
HTTP/1.1 200 OK
---

# Proof
[full terminal output](001-evidence.txt)

## What I learned
-A 502 does not always mean Nginx is down. the app behind it may be stopped. 
-A small typing mistake in command can cause an error, so i check the command carefully before running it.
