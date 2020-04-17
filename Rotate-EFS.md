- Create a new file system
- Mount EFS on batch instances
- Update a template to launch instances <- Don't remove old entry
- Rotate web instances
- Update database record
- Update crontab

```
efsid=fs-0000
dir=/efs/twitter$(date "+%m%d")
mkdir -p $dir
echo "${efsid}:/ $dir efs tls,_netdev" >>/etc/fstab
mount $dir
```