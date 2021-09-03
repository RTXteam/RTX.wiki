# Caveat

This is a draft operations page for the ARAX system. It is not complete. We are working on filling it with instructions and procedures.

# What to do when NCATS restarts the `arax.ncats.io` instance

1. establish a remote terminal session in the instance: `ssh username@arax.ncats.io`
2. start the `rtx1` container: `sudo docker start rtx1`
3. start apache2 inside the container: `sudo docker exec -it rtx1 service apache2 start`
4. start mysql inside the container: `sudo docker exec -it rtx1 service mysql start`
5. point your browser at https://arax.ncats.io and run a test query


