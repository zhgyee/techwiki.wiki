# Introduction #

Add your content here.


# Details #
# ubuntu 配置 #
```
/etc/nginx/sites-available/default
```

# 限速 #
```
server {
        location /200k {
                limit_rate 200k;
                autoindex on;
        }
}
```