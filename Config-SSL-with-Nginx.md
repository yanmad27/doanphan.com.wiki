## Config SSL with Nginx
***Reference*** 
- [Certbot](https://certbot.eff.org/)
- [How to secure nginx with lets encrypt centos 7](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-centos-7)
- [Nginx](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)

## Config new subdomain
***Create dns record***
1. Access DNS management
2.  Add record (host: SUB_DOMAIN, type: A, TTL: default, value: 112.197.2.168)

***Config nginx subdomain***
1. SSH Server
2. ```cp /etc/nginx/conf.d/jenkins.amuletstore.net.conf /etc/nginx/conf.d/SUB_DOMAIN.amuletstore.net.conf```
3. Change ```server_name jenkins.amuletstore.net;``` to ```server_name subdomain.amuletstore.net;``` (2 places)
4. Change ```proxy_pass "http://127.0.0.1:8080"``` to ```proxy_pass "http://127.0.0.1:SUB_DOMAIN_PORT"```
5. ```systemctl restart nginx```

***Enjoy subdomain.amuletstore.net



# Renew certbot certificate (Using when ssl certificate expired only)

First of all, stop nginx ```sudo service nginx stop```

## For `amuletstore.net`

The bellow command using for nginx
```sudo certbot renew --nginx --preferred-challenges=http```

## For `*.amuletstore.net`
```certbot certonly --manual -d '*.amuletstore.net'```

Add new DNS record(info in above command) to Matbao

Start nginx ```sudo service nginx start```

