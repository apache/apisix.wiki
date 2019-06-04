* [CentOS 7](#centos_7)
* [CentOS 6](#centos_6)
* [Debian 9](#debian_9)
* [Ubuntu_18.04](#ubuntu_18.04)

CentOS 7
========

```shell
# add OpenResty source
$ sudo yum install yum-utils
$ sudo yum-config-manager \
    --add-repo https://openresty.org/package/centos/openresty.repo

# install OpenResty and compile tools
$ sudo yum install -y git automake autoconf gcc pcre-devel libtool \
    gcc+ gcc-c++ luarocks etcd openresty curl

# install apisix server
$ luarocks install apisix

# start etcd server
$ sudo service etcd start

# start apisix server
$ sudo apisix start

# add new route
$ curl http://127.0.0.1:2379/v2/keys/apisix/routes/1 -X PUT -d value='
{
	"methods": ["GET"],
	"uri": "/index.html",
	"id": 1,
	"plugin_config": {
		"limit-count": {
			"count": 2,
			"time_window": 60,
			"rejected_code": 503,
			"key": "remote_addr"
		}
	},
	"upstream": {
		"type": "roundrobin",
		"nodes": {
			"39.97.63.215:80": 1
		}
	}
}'

# make a test
$ curl -i http://127.0.0.1:9080/index.html
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 13175
Connection: keep-alive
X-RateLimit-Limit: 2
X-RateLimit-Remaining: 0
Server: APISIX web server
Date: Mon, 03 Jun 2019 12:58:47 GMT
Last-Modified: Wed, 24 Apr 2019 00:14:17 GMT
ETag: "5cbfaa59-3377"
Accept-Ranges: bytes

...
```

CentOS 6 
========

TODO

The compilation of `libr3` relies on later versions of `autoconf` and `pcre`, but the CentOS 6 comes with a lower version, will support CentOS 6 later.

Debian 9
========

```shell
# add OpenResty source
$ wget -qO - https://openresty.org/package/pubkey.gpg | sudo apt-key add -
$ sudo apt-get -y install software-properties-common
$ sudo add-apt-repository -y "deb http://openresty.org/package/debian $(lsb_release -sc) openresty"
$ sudo apt-get update

# install etcd
$ wget https://github.com/etcd-io/etcd/releases/download/v3.3.13/etcd-v3.3.13-linux-amd64.tar.gz
$ tar -xvf etcd-v3.3.13-linux-amd64.tar.gz
$ cd etcd-v3.3.13-linux-amd64
$ cp -a etcd etcdctl /usr/bin/

# install OpenResty and compile tools
$ sudo apt-get install -y git etcd openresty curl luarocks
$ sudo apt-get install -y check libpcre3 libpcre3-dev libjemalloc-dev \
    libjemalloc1 build-essential libtool automake autoconf pkg-config

# install apisix server
$ luarocks install apisix

# start etcd server
$ nohup etcd &

# start apisix server
$ sudo apisix start

# add new route
$ curl http://127.0.0.1:2379/v2/keys/apisix/routes/1 -X PUT -d value='
{
	"methods": ["GET"],
	"uri": "/index.html",
	"id": 1,
	"plugin_config": {
		"limit-count": {
			"count": 2,
			"time_window": 60,
			"rejected_code": 503,
			"key": "remote_addr"
		}
	},
	"upstream": {
		"type": "roundrobin",
		"nodes": {
			"39.97.63.215:80": 1
		}
	}
}'

# make a test
$ curl -i http://127.0.0.1:9080/index.html
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 13175
Connection: keep-alive
X-RateLimit-Limit: 2
X-RateLimit-Remaining: 0
Server: APISIX web server
Date: Mon, 03 Jun 2019 12:58:47 GMT
Last-Modified: Wed, 24 Apr 2019 00:14:17 GMT
ETag: "5cbfaa59-3377"
Accept-Ranges: bytes

...
```

### Ubuntu 18.04

```
# add OpenResty source
$ wget -qO - https://openresty.org/package/pubkey.gpg | sudo apt-key add -
$ sudo apt-get -y install software-properties-common
$ sudo add-apt-repository -y "deb http://openresty.org/package/ubuntu $(lsb_release -sc) main"
$ sudo apt-get update

# install OpenResty, etcd and some compilation tools
$ sudo apt-get install -y git etcd openresty curl luarocks
$ sudo apt-get install -y check libpcre3 libpcre3-dev libjemalloc-dev \
    libjemalloc1 build-essential libtool automake autoconf pkg-config

# install apisix server
$ luarocks install apisix

# start etcd server
$ sudo service etcd start

# start apisix server
$ sudo apisix start

# add new route
$ curl http://127.0.0.1:2379/v2/keys/apisix/routes/1 -X PUT -d value='
{
	"methods": ["GET"],
	"uri": "/index.html",
	"id": 1,
	"plugin_config": {
		"limit-count": {
			"count": 2,
			"time_window": 60,
			"rejected_code": 503,
			"key": "remote_addr"
		}
	},
	"upstream": {
		"type": "roundrobin",
		"nodes": {
			"39.97.63.215:80": 1
		}
	}
}'

# make a test
$ curl -i http://127.0.0.1:9080/index.html
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 13175
Connection: keep-alive
X-RateLimit-Limit: 2
X-RateLimit-Remaining: 0
Server: APISIX web server
Date: Mon, 03 Jun 2019 12:58:47 GMT
Last-Modified: Wed, 24 Apr 2019 00:14:17 GMT
ETag: "5cbfaa59-3377"
Accept-Ranges: bytes
```
