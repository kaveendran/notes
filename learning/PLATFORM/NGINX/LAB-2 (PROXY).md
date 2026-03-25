Reverse proxy 

what are the difference between proxy and the reverse proxy actually ??
Proxy 
![[Pasted image 20251208222446.png]]

* Forward proxy protects the clients identity.
* Helps to bypass the browsing restrictions.




Reverse proxy
![[Pasted image 20251208222549.png]]


what is reverse proxy 
![[Pasted image 20251208220624.png]]

forward the requests to the relevant services is done by the reverse proxy 


so setup the docker container monitoring and the temporal ui in a way 

with the path /debug/temporal     /debug/monitor 


nginx path problem 

#### 1. The Problem Statement

When accessing Dozzle behind an Nginx reverse proxy using a sub-path (e.g., `domain.com/debug/dozzle/`), the browser displays a **blank white screen**.

**Root Cause (Asset Path Mismatch):** By default, Dozzle assumes it is running at the root of the domain (`/`).

1. Dozzle sends an `index.html` requesting assets from the root: `<script src="/app.js">`.
    
2. The browser requests `domain.com/app.js`.
    
3. **Nginx Failure:** Nginx checks the URL `/app.js`. This **does not match** the `/debug/dozzle/` location block.
    
4. Nginx falls back to the default root location (`/`), serving the Angular app or a 404 error instead of the Dozzle script.
    
5. The Dozzle application fails to initialize, resulting in a white screen.

so from the dozzle side we need to append this things actually !!



??  why  the header and request body details need to be passed to proxy

We are passing these headers because without them, your backend services (Temporal, Dozzle, Python API) are effectively **blind**.

By default, when Nginx sits in the middle, it "masks" the original user. Here is why passing those details is critical for your specific setup with OCI and Nginx.

Think of **Nginx** as the **Hotel Receptionist** at the front desk.

1. **The "Host Machine" (The Hotel):** This is your server (the building).
    
2. **The Internet (The Public):** Users are outside trying to get in.
    
3. **The "Localhost" Apps (The Rooms):** Your Python API, Temporal, and Dozzle are like people working in different back rooms (Room 8080, Room 9090). They are locked inside; the public cannot walk directly into their rooms.

