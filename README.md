@Amansingh-cpu263 ➜ /workspaces/Docker15dec (main) $ 
@Amansingh-cpu263 ➜ /workspaces/Docker15dec (main) $ docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
@Amansingh-cpu263 ➜ /workspaces/Docker15dec (main) $ docker ps -a
CONTAINER ID   IMAGE                  COMMAND                  CREATED          STATUS                            PORTS                                     NAMES
1246aa4b0702   aman-website:v2        "/docker-entrypoint.…"   12 minutes ago   Exited (255) About a minute ago   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   aman-website-container
3eb4d8e5336e   nextops-dashboard:v1   "/docker-entrypoint.…"   2 hours ago      Exited (255) 34 minutes ago       0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   nextops-app
@Amansingh-cpu263 ➜ /workspaces/Docker15dec (main) $ 