## Config SSL with Nginx
***Reference*** 
- [Certbot](https://certbot.eff.org/)
- [How to secure nginx with lets encrypt centos 7](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-centos-7)
- [Nginx](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)

## Config new subdomain
***Create dns record***
1. Access DNS management
2.  Add record (host: SUB_DOMAIN, type: A, TTL: default, value: xxx.xxx.xxx.xxx)

***Config nginx subdomain***
1. SSH Server 
2. Open nginx.conf ```nano /etc/nginx/nginx.conf```
3. Copy ```server {...}``` block
3. Redirect to ```cd /etc/nginx/conf.d```
4. Create config file ```touch SUB_DOMAIN.doanphan.com.conf``` 
5. Paste copied ```server {...}``` and set server_name value to _SUB_DOMAIN.doanphan.com_
6. Then add ```location / { proxy_pass http://localhost:SUB_DOMAIN_PORT; }``` and close file
7. Content will like below
```
server {
      ...

      server_name  SUB_DOMAIN.doanphan.com;
      location / {
              proxy_pass localhost:SUB_DOMAIN_PORT;
      }

      ...
}
```
8. Restart Nginx ```systemctl restart nginx```

***Enjoy subdomain.amuletstore.net



# Renew certbot certificate (Using when ssl certificate expired only)

First of all, stop nginx ```sudo service nginx stop```

Then perform ```sudo certbot --nginx```, remember read command's content.

Final restart nginx ```sudo service nginx start```

