 play ground : https://nginx-playground.wizardzines.com/

Web servers ---> hard ware & software 
- If you use a **physical appliance** to split the traffic to them $\rightarrow$ **Hardware Load Balancing**.
- If you use **NGINX** to split the traffic to them $\rightarrow$ **Software Load Balancing**.

NOTE :
NGINX have more features actually.
1. Act as reverse proxy through rerouting 
2. Serve static content
3. SSL Termination ( need to know what is that ??) [[PROTOCOL SECURITY]]
4. Caching
5. Rate Limiting (What is this ??)

SERVER MODELS
1. Process based system 
	* Every request is handled by the single process allocated memory for that process 
2. Thread based system
	* The Threads generated from the process handle the requests (thread a task inside the process)
3.  Event driven Async (NGINX) using the process (core count will determine the process)
	* Request the event & async loops without waiting handle other requests 

NGINX WORKFLOW
![[Pasted image 20251206224401.png]]



NGINIX USECASES

1. serve static web pages 
	![[Pasted image 20251206223858.png]]



2. Reverse proxy
	1. Middle man who routs the multiple applications that run inside the server 
	![[Pasted image 20251206224125.png]]
?? does the back end needs to exposed to outside so the client can fetch data and things  
yes the front end app runs on the browser so it needs those things 

3. Load balancing
	for same process and service route the request for the different bckend and things 

(nginx file paths in ubuntu server)

| Path                          | Purpose             | Analogy                                             |
| :---------------------------- | :------------------ | :-------------------------------------------------- |
| `/etc/nginx/nginx.conf`       | **Global Settings** | The Building Manager (sets the rules for everyone). |
| `/etc/nginx/sites-available/` | **Your Configs**    | The "Drafts" folder on your desktop.                |
| `/etc/nginx/sites-enabled/`   | **Active Sites**    | The "Publish" button.                               |
| `/var/log/nginx/`             | **Logs**            | The Security Camera footage.                        |
| `/var/www/`                   | **Website Files**   | The actual rooms where content lives.               |

Lab 1 :(Static file serving)
server static site  DONE 
[[LAB-1]]

Lab 2 :(Reverse Proxy)
[[LAB-2 (PROXY)]]




