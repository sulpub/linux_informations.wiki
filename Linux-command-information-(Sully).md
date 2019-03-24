# List of Linux command

## For filtrering the authentification log

//see the last 20 lines of the files

**tail -n 20 /var/log/messages**

//List Accepeted connexion on the auth.log file (linux session)

**more /var/log/auth.log |grep  Accepted**
