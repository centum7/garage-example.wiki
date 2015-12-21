Welcome to the garage-example wiki

[クックパッドのブログ](http://techlife.cookpad.com/entry/2014/11/06/100000)

```
export http_proxy="http://localhost:3000"
```




```
curl: (7) couldn't connect to host
[vagrant@localhost curl-7.37.0]$ echo $http_proxy

[vagrant@localhost curl-7.37.0]$ export http_proxy="http://プロキシのIPアドレス:ポート番号"
[vagrant@localhost curl-7.37.0]$ export http_proxy="http://localhost:3000"
[vagrant@localhost curl-7.37.0]$
[vagrant@localhost curl-7.37.0]$ echo $http_proxy
http://localhost:3000
[vagrant@localhost curl-7.37.0]$ curl -u "$APPLICTION_ID:$APPLICATION_SECRET" -XPOST http://localhost:3000/oauth/token -d 'grant_type=password&username=alice@example.com'
curl: (7) couldn't connect to host
[vagrant@localhost curl-7.37.0]$

```
このコマンドはrailsサーバーを動かしてやるようだ。..

```

[vagrant@localhost curl-7.37.0]$ curl -u "$APPLICTION_ID:$APPLICATION_SECRET" -XPOST http://localhost:3000/oauth/token -d 'grant_type=password&username=alice@example.com' # Then you got access token
{"access_token":"f54487f455b83f3e8a2cab2a625741c6409156e6848d01fca9ccf8483a33677a","token_type":"bearer","expires_in":7200,"scope":"public"}[vagrant@localhost curl-7.37.0]$
[vagrant@localhost curl-7.37.0]$

```


```

[vagrant@localhost curl-7.37.0]$
[vagrant@localhost curl-7.37.0]$ curl -XGET -H "Authorization: Bearer $ACCESS_TOKEN" http://localhost:3000/v1/users
{"status_code":401,"error":"Unauthorized (invalid token)"}[vagrant@localhost curl-7.37.0]$
[vagrant@localhost curl-7.37.0]$

```