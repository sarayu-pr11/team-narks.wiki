Deployment Plan
- Hardware: Ordered CanaKit Raspberry Pi 4 for the deployment process
- download VNC viewer so you can access the Raspberry Pi anywhere
- use terminal to set up Github environment on deployment host - make sure clone and cd name match repository
- verify virtual environment and set up PIP packages to run the Web Application - needs requirements.txt
- install and use terminal to test Gunicorn in browser - now the virtual environment is ready
- create Gunicorn and Nginx configuration files to run Web Application as a service - validate these files to enable permanent services
- visit freenom.com to register public IP address to a domain
- use certbot to ensure Web Application is secure

Frequency/Release Day Policies 
- Any updates/commits to the deployed website will need to be added using the terminal
- Website should be updated at least once a week, but twice a week is ideal
- All commits should be done and pushed to the website the evening before the deadline 
- Backup Deployment Managers in order: Riya, Sarayu, Natalie, Abigail
- Order of commits to deployed website: Kamryn, Riya, Sarayu, Natalie, Abigail

Domain: https://studycalm.ddns.net:5000