## Installing s3cmd s3 client
`salt-call state.apply components.s3clients`

## Add clusterip address to `/etc/hosts`
e.g.
>172.16.8.1  s3.seagate.com sts.seagate.com iam.seagate.com   sts.cloud.seagate.com

## Create s3 account using s3iamcli
e.g.
>[root@smc21-m10 eos-prvsnr]# s3iamcli createaccount -n SanityAccountToDeleteAfterUse -e SanityAccountToDeleteAfterUse@sanitybucket.com --ldapuser sgiamadmin --ldappasswd ldapadmin
AccountId = 828634098320, CanonicalId = c0d3ee09f15e4c63ba60a119e3aea27acb86e2d59d5b4fc09cbb21d3ca1dd2f5, RootUserName = root, AccessKeyId = TfyaGuDsT6-yICzzmlXoGw, SecretKey = 0+yyCrFRDt6NBQ1lQg9rvhuuLy1vOwyqdg35ifRW

## Create s3 bucket
e.g.
>s3cmd --access_key=TfyaGuDsT6-yICzzmlXoGw --secret_key=0+yyCrFRDt6NBQ1lQg9rvhuuLy1vOwyqdg35ifRW mb "s3://sanitybucket"
>[root@smc21-m10 eos-prvsnr]# s3cmd --access_key=TfyaGuDsT6-yICzzmlXoGw --secret_key=0+yyCrFRDt6NBQ1lQg9rvhuuLy1vOwyqdg35ifRW mb "s3://sanitybucket"
>Bucket 's3://sanitybucket/' created

> [root@smc21-m10 eos-prvsnr]# s3cmd --access_key=TfyaGuDsT6-yICzzmlXoGw --secret_key=0+yyCrFRDt6NBQ1lQg9rvhuuLy1vOwyqdg35ifRW >ls
>2020-03-31 03:28  s3://sanitybucket
