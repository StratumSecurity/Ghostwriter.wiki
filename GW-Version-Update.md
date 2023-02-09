The following steps were used to update the GW version on a server.

Prerequisites for new installs run:
```
git clone https://github.com/StratumSecurity/Ghostwriter.git
```

Update Steps
```
git pull
git checkout v3.2.1-custom
./ghostwriter-cli-linux containers down
./ghostwriter-cli-linux containers build
./ghostwriter-cli-linux containers up
```

For TLS certs:
Review the readme.md file under the GW ssl directory - default nginx configuration looks for certs in the /ssl dir in the GW dir

Reference: https://www.ghostwriter.wiki/getting-started/updating-ghostwriter#installing-updates