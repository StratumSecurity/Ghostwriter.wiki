The following steps were used to update the GW version on a server.

Prerequisites for new installs run:
```
git clone https://github.com/StratumSecurity/Ghostwriter.git
```

### Update Steps
```
git pull
git checkout v3.2.1-custom
./ghostwriter-cli-linux containers down
./ghostwriter-cli-linux containers build
```

### Data Purge on each deploy
1. Delete the Informational severity role
2. Delete the Assessment Lead and Operator roles (We only need Security Consultant and Peer Reviewer)
3. Make sure the Figure Casing configuration is unchecked

### For TLS certs
Review the readme.md file under the GW ssl directory - default nginx configuration looks for certs in the /ssl dir in the GW dir

Reference: https://www.ghostwriter.wiki/getting-started/updating-ghostwriter#installing-updates

Disk cleanup with Docker - make sure latest containers are running to prevent deleting latest resources.  
https://docs.docker.com/config/pruning/  
https://docs.docker.com/engine/reference/commandline/builder_prune/