```
# curl https://dl.eff.org/certbot-auto -o /usr/bin/certbot-auto
# chmod 700 /usr/bin/certbot-auto
```

```
# certbot-auto certonly --webroot -w [public root dir] -d egotter.com --email [email] --debug
```

- [Install certbot-auto](https://qiita.com/MashMorgan/items/56498f276c54406b1928)
- [About ELB and SSL cert](https://qiita.com/hidekuro/items/482520f220a305dc147b)
- [Replace the SSL Certificate for Your Classic Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-update-ssl-cert.html)