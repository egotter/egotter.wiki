**Update 2023/07/09**

https://certbot.eff.org/lets-encrypt/otherpip-nginx

```
yum install -y augeas-libs
yum install -y python38 python38-devel
python3 -m pip install --upgrade pip
# python3 -m ensurepip --upgrade
pip install urllib3==1.26.6
pip install certbot certbot-nginx
/usr/local/bin/certbot certonly --nginx
```

----

**Update 2021/03/16**

https://certbot.eff.org/lets-encrypt/otherpip-nginx

```
yum install -y augeas-libs
python3 -m venv /opt/certbot/
/opt/certbot/bin/pip install --upgrade pip
/opt/certbot/bin/pip install certbot certbot-nginx
ln -s /opt/certbot/bin/certbot /usr/bin/certbot
certbot certonly --nginx
```

----

**Outdated**

**NOTICE: Run this script on web instances**

```
# curl https://dl.eff.org/certbot-auto -o /usr/bin/certbot-auto
# chmod 700 /usr/bin/certbot-auto

# Amazon Linux 2
# https://qiita.com/MysteriousMonkey/items/f26316447c1ff390ce21
```

```
# certbot-auto certonly --webroot -w /var/egotter/public -d egotter.com --email [email] --debug
```

## ImportError: No module named cryptography

```
pip install -U pip virtualenv cryptography
rm -rf /opt/eff.org/certbot/
```

- [Install certbot-auto](https://qiita.com/MashMorgan/items/56498f276c54406b1928)
- [About ELB and SSL cert](https://qiita.com/hidekuro/items/482520f220a305dc147b)
- [Replace the SSL Certificate for Your Classic Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-update-ssl-cert.html)

## virtualenv: error: unrecognized arguments: --no-site-packages

```
pip uninstall virtualenv
pip install virtualenv==16.7.9
```
