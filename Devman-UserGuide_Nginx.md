<pre>
sudo adduser devman
sudo su - devman
mkdir works

cd works
git clone https://github.com/zy-sunshine/devman.git
cd ~

export PATH=$PATH:"~/works/devman/devman/scripts"
virtualenv uwsgi-venv
source uwsgi-venv/bin/activate

DEVMAN_WORKDIR=/home/devman python ~/works/devman/devman/srcs/manage.py migrate --run-syncdb
</pre>
给予 devman 用户访问 git 组文件的权限（因为网站程序跑在 devman 用户进程中，但需要修改 /etc/ssoauth/ssousers.txt(git 组文件)）

gpasswd -a devman git

因为 ssoauth 下的所有用户所属组为 git，因此想要在 git hook post-receive 中做一些 root 权限的事情可以按照如下方法：
* 在 /etc/sudoers 中加入
<pre>
%git  ALL=(ALL:ALL)  NOPASSWD:ALL
</pre>
* 在 hooks/post-receive 中加入
<pre>
sudo -S su - user -c "/path/to/updagtehook.sh 2>&1 >> $logfile"
</pre>


== 配置 trac ==

=== 配置 nginx ===
启动 tracd 的命令：
<pre>
+++ b/devman/scripts/restart-tracd.sh
@@ -0,0 +1,4 @@
+#!/bin/bash
+
+ps aux | grep "/home/devman/trac" | awk '{print $2}' | xargs kill -9
+tracd -d -b 127.0.0.1 -p 3050 --pidfile=/home/devman/tracd.3050 --protocol=http -e /home/devman/trac --base-path=/dmprojs/trac

</pre>
配置 nginx：
<pre>
--- a/devman/scripts/devman_nginx.conf
+++ b/devman/scripts/devman_nginx.conf
@@ -4,6 +4,10 @@ upstream django_devman {
     # server 127.0.0.1:8001; # for a web port socket (we'll use this first)
 }
 
+upstream dmprojs_trac {
+    server  127.0.0.1:3050;
+}
+
 # configuration of the server
 server {
     # the port your site will be served on
@@ -75,4 +79,24 @@ server {
         #fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name/index.php;
         #include fastcgi_params;
     }
+
+    location /dmprojs/trac {
+        auth_request /auth_devman;
+        auth_request_set $username $upstream_http_x_username;
+        error_page 500 =401 /error/401;
+        proxy_set_header  REMOTE_USER        $username;
+
+        proxy_pass      http://dmprojs_trac;
+        include         /etc/nginx/proxy_params;
+    }
+
+    location ~ /dmprojs/trac/(.*?)/chrome/common {
+        rewrite /dmprojs/trac/(.*?)/chrome/common/(.*) /htdocs/$2 break;
+        root    /home/devman/uwsgi-venv/lib/python2.7/site-packages/trac;
+    }
+
+    location ~ /dmprojs/trac/(.*)/chrome/site {
+        rewrite /dmprojs/trac/(.*)/chrome/site/(.*) /$1/htdocs/$2 break;
+        root    /home/devman/trac;
+    }
 }
</pre>
=== 配置 trac 的 SSO ===
根据 http://project.0dayku.com/dmprojs/trac/0dayku/wiki/TracStandalone#UsingAuthentication
trac 的 plugin 中添加
remote-user-auth.py
<pre>
from trac.core import *
from trac.config import BoolOption
from trac.web.api import IAuthenticator

class MyRemoteUserAuthenticator(Component):

    implements(IAuthenticator)

    obey_remote_user_header = BoolOption('trac', 'obey_remote_user_header', 'false', 
               """Whether the 'Remote-User:' HTTP header is to be trusted for user logins 
                (''since ??.??').""") 

    def authenticate(self, req):
        if self.obey_remote_user_header and req.get_header('Remote-User'): 
            return req.get_header('Remote-User') 
        return None

</pre>

trac.ini 中添加

<pre>
[components]
remote-user-auth.* = enabled
[trac]
obey_remote_user_header = true
</pre>
