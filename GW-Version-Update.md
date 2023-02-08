The following steps were used to update the GW version on a server.

1. Download the latest custom branch code using the zip download link from GitHub
2. Unzip the latest version zip file
3. In the current GW version directory, run:  
   sudo ghostwriter-cli-linux containers down
4. In the new GW version directory, run:   
   sudo ghostwriter-cli-linux containers build  
   sudo ghostwriter-cli-linux containers up
5. Remove the old GW version directory after confirming new version is working

Reference: https://www.ghostwriter.wiki/getting-started/updating-ghostwriter#installing-updates