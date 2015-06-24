<pre><code>
#user  nobody;                                                                                                                 
worker_processes  1;

#error_log  logs/error.log;                                                                                                    
#error_log  logs/error.log  notice;                                                                                            
#error_log  logs/error.log  info;                                                                                              

#pid        logs/nginx.pid;                                                                                                    


events {
    worker_connections  1024;
}


http {
    passenger_root /usr/local/rvm/gems/ruby-2.2.2/gems/passenger-5.0.8;
    passenger_ruby /usr/local/rvm/gems/ruby-2.2.2/wrappers/ruby;
    # Only for development purposes.                                                                                               
    # Remove this line when you upload an actual application.                                                                      
    # For * TESTING * purposes only.                                                                                               
    passenger_app_env development;

    include       mime.types;
    default_type  application/octet-stream;

    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '                                                 
    #                  '$status $body_bytes_sent "$http_referer" '                                                             
    #                  '"$http_user_agent" "$http_x_forwarded_for"';                                                           

    #access_log  logs/access.log  main;

    sendfile        on;
    #tcp_nopush     on;                                                                                                        

    #keepalive_timeout  0;                                                                                                     
    keepalive_timeout  65;

    #gzip  on;                                                                                                                 

    server {
        listen       80;
        server_name  cwa_production;

        root /home/deployer/apps/cwa/current/public;

        passenger_enabled on;

    }

    server {
        listen       81;
        server_name  cwa_staging;

        root /home/deployer/apps/cwa_sta/current/public;

        passenger_enabled on;

    }

    server {
        listen       82;
        server_name  cwa_development;

        root /home/deployer/apps/cwa_dev/current/public;

        passenger_enabled on;

    }

    # another virtual host using mix of IP-, name-, and port-based configuration                                               
    #                                                                                                                          
    #server {                                                                                                                  
    #    listen       8000;                                                                                                    
    #    listen       somename:8080;                                                                                           
    #    server_name  somename  alias  another.alias;                                                                          

    #    location / {                                                                                                          
    #        root   html;                                                                                                      
    #        index  index.html index.htm;                                                                                      
    #    }                                                                                                                     
    #} 

    # HTTPS server                                                                                                             
    #                                                                                                                          
    #server {                                                                                                                  
    #    listen       443 ssl;                                                                                                 
    #    server_name  localhost;                                                                                               

    #    ssl_certificate      cert.pem;                                                                                        
    #    ssl_certificate_key  cert.key;                                                                                        

    #    ssl_session_cache    shared:SSL:1m;                                                                                   
    #    ssl_session_timeout  5m;                                                                                              

    #    ssl_ciphers  HIGH:!aNULL:!MD5;                                                                                        
    #    ssl_prefer_server_ciphers  on;                                                                                        

    #    location / {                                                                                                          
    #        root   html;                                                                                                      
    #        index  index.html index.htm;                                                                                      
    #    }                                                                                                                     
    #}
}
</code></pre>