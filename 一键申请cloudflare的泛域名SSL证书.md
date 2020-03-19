
#### 安装Caddy
```
curl https://getcaddy.com | bash -s personal tls.dns.cloudflare
```

#### 设置环境变量
```
export CLOUDFLARE_API_KEY="4993d7315d4c72770242357da"  #CloudFlare账户API
export CLOUDFLARE_EMAIL="moerats@live.com"  #CloudFlare账户邮箱
```

#### 配置caddy信息
```
{$V2RAY_DOMAIN}:{$V2RAY_OUTSIDE_PORT}
{
  root /srv/www
  log ./caddy.log
  proxy {$V2RAY_PATH} 127.0.0.1:{$V2RAY_PORT} {
    websocket
    header_upstream -Origin
  }
  gzip
  tls {$V2RAY_EMAIL} {
    protocols tls1.2 tls1.3
    # remove comment if u want to use cloudflare (for DNS challenge authentication)
    dns cloudflare
  }
}
```
#### 启动caddy
```
caddy -conf Caddyfile
```
接下来几秒钟后，会自动给你生成一个通配符SSL证书，证书存放路径为
```
~/.caddy/acme/acme-v02.api.letsencrypt.org/sites/
```

参考 https://www.moerats.com/archives/900/