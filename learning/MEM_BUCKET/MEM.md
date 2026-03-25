how to see which port uses which services  
ss - socket status 
t tcp
u udp 
l listen 
n numeric 
p process

grep :80

sudo ss -tulnp | grep :80  will show the process that running on the port 80 actually !!


docker system prune
docker system prune -a
docker system prune -a --volumes

| Command | Deletes Stopped Containers? | Deletes Dangling Images? | Deletes **Unused Tagged** Images? | Deletes **Volumes** (Data)? |
| :--- | :--- | :--- | :--- | :--- |
| `docker container prune` | ✅ Yes | ❌ No | ❌ No | ❌ No |
| `docker system prune` | ✅ Yes | ✅ Yes | ❌ No | ❌ No |
| `docker system prune -a` | ✅ Yes | ✅ Yes | ✅ Yes | ❌ No |
| `docker system prune -a --volumes` | ✅ Yes | ✅ Yes | ✅ Yes | ✅ **YES** (Danger) |