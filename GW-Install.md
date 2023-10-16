1. Install Docker-Engine  
   https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository
2. Install Docker-Compose if not installed  
3. Create a symlink under /usr/bin docker-compose  
   ln -s /usr/libexec/docker/cli-plugins/docker-compose /usr/bin/docker-compose
4. git clone the custom GW repo under /opt/  
5. Drop Stratum cert under /ssl/ dir once given  
6. ./ghostwriter-cli-linux config allowhost [IP ADDRESS or DOMAIN]  
   ./ghostwriter-cli-linux containers down  
   ./ghostwriter-cli-linux containers up  
7. Add data and make some changes in admin panel:  
   Add custom project types:  
   - Mobile Application Assessment
   - Azure Cloud Assessment, AWS Cloud Assessment, GCP Cloud Assessment, and Office365 Assessment

   Severity update:
   - Rename Informational to BEST PRACTICE  
   - Update severity to all caps and set correct colors: critical (#93001B), best practice (#3F6BAF), the rest in code stratum/enums.py

   Add custom project role:  
   - Security Consultant

   Add custom finding types:  
   - Code Review, Internal, External

   Global Report Configuration Changes:
   - Set default report name to {client} - {assessment_type} - {title} - v1

   Global Settings
   - Set to New York time (EST)

   Import findings boilerplate, templates, and add users