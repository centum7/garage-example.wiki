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