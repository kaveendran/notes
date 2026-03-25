### **Task 1: The "Digital Agency" Launch**

**Topic:** Static Content Serving

**Scenario:** You have been hired to host a landing page for a new digital agency called "NeonWeb." They have simple HTML/CSS files. Your goal is to configure Nginx to serve these files on port 80.

**The Lab:**

1. **Prepare the Content:** Create a directory for the site and a dummy `index.html` file.
    
    Bash
    
    ```
    sudo mkdir -p /var/www/neonweb
    echo "<h1>Welcome to NeonWeb Agency</h1>" | sudo tee /var/www/neonweb/index.html
    ```
    
2. **Configure Nginx:** Create a new configuration file in `/etc/nginx/conf.d/neonweb.conf` (or `/etc/nginx/sites-available/` and symlink it if using that style).
    
    Nginx
    
    ```
    server {
        listen 80;
        server_name localhost;  # Or your domain/IP if you have one
    
        # The specific path to your files
        root /var/www/neonweb;
        index index.html;
    
        location / {
            try_files $uri $uri/ =404;
        }
    }
    ```
    
3. **Test & Reload:** Always test your syntax before reloading!
    
    Bash
    
    ```
    sudo nginx -t
    sudo systemctl reload nginx
    ```
    

**Verification:** Open your browser (or use `curl http://localhost`) and you should see "Welcome to NeonWeb Agency".


symbolic links or shortcuts the deeply nested files that needed to access easily for that we use the symmbolic link in ubuntu 

enable the site ??  if changes were maded in teh sites available config the link will reflect that instantly 
```
```
```
sudo ln -s /etc/nginx/sites-available/neonweb /etc/nginx/sites-enabled/
```
```
sudo rm /etc/nginx/sites-enabled/neonweb
```

```
server {
	# port to liten
    listen 80;
    # server name or domain 
    server_name localhost;
	
	# serving root path 
    root /var/www/static-site;
    # index file 
    index index.html;
	
	# the locations need to be resolved 
    location / {
        try_files $uri $uri/ =404;
    }
}
```