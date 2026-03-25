# Nginx Stream Proxy & OSI Model Study Note

## Nginx Stream Module (Layer 4)

The Stream module allows Nginx to proxy raw network traffic (TCP and UDP) rather than just HTTP. It acts as a "pipe" moving data without inspecting the application-level content.

Key Use Cases

• Database Load Balancing: (MySQL, PostgreSQL, MongoDB)
• Mail Proxying: (IMAP, SMTP)
• DNS Proxying: (UDP traffic)
• SSL Termination: For non-HTTP applications.

Basic Load Balancing Config (TCP)

```
stream {
    upstream db_backend {
        least_conn; # Algorithm: Least Connections
        server 192.168.1.50:3306;
        server 192.168.1.51:3306;
    }
    server {
        listen 3306;
        proxy_pass db_backend;
        proxy_connect_timeout 1s;
        proxy_timeout 3s;
    }
}
```


## The OSI Model

A framework to understand network communications in 7 logical layers.


The 7 Layers
1. Physical: Hardware, cables, and bits.
2. Data Link: MAC addresses, Ethernet.
3. Network: IP addresses and routing
4. Transport (Layer 4): TCP/UDP. This is where the Nginx Stream module operates. It only sees IPs and Ports.
5. Session: Connection management.
6. Presentation: Data encryption (SSL/TLS) and formatting.
7. Application (Layer 7): HTTP, FTP, DNS. This is where the Nginx HTTP module operates. It can see URLs, Cookies, and Headers.

  

