# Nginx
* nginx uses an asynchronous event-driven model which provides more predictable performance under load
* All nginx configuration files are located in the /etc/nginx/ directory. 
* The primary configuration file is /etc/nginx/nginx.conf.

* sudo apt-get update  
* sudo apt-get install nginx  
* nginx.conf basic behavior of server
* cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.backup  
* service nginx reload
* 
* 
```
server {  
    listen 80;
    server_name example1.com;
    location / {
        proxy_pass http://localhost:3030;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}


server {  
    listen 80;
    server_name example2.com;
    location / {
        proxy_pass http://localhost:3040;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```
* sudo nginx -s reload 


# Apache
sudo apt-get update
sudo apt-get install apache2
sudo nano /etc/apache2/sites-available/default
