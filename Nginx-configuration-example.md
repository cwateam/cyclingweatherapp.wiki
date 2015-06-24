<pre><code>
user www-data;                                                                                                                 
worker_processes 4;
pid /var/run/nginx.pid;                                                                                                  

events {
    worker_connections  1024;
}

http {
    ##
    # Basic Settings
    ##

    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;
    # server_tokens off;
    
    # server_names_hash_bucket_size 64;
    # server_name_in_redirect off;

    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    ##
    # SSL Settings
    ##

    ssl_protocols TLSv1 TLSv1.1 TLSv1.2; # Dropping SSLv3, ref: POODLE
    ssl_prefer_server_ciphers on;

    ##
    # Logging Settings
    ##

    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;

    ##
    # Gzip Settings
    ##

    gzip on;
    gzip_disable "msie6";

    # gzip_vary on;
    # gzip_proxied any;
    # gzip_comp_level 6;
    # gzip_buffers 16 8k;
    # gzip_http_version 1.1;
    # gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    passenger_root /usr/local/rvm/gems/ruby-2.2.2/gems/passenger-5.0.8;
    passenger_ruby /usr/local/rvm/gems/ruby-2.2.2/wrappers/ruby;
    # Only for development purposes.                                                                                               
    # Remove this line when you upload an actual application.                                                                      
    # For * TESTING * purposes only.                                                                                               
    #passenger_app_env development;

    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '                                                 
    #                  '$status $body_bytes_sent "$http_referer" '                                                             
    #                  '"$http_user_agent" "$http_x_forwarded_for"';                                                           

    #access_log  logs/access.log  main;                                                                                                        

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
}
</code></pre>