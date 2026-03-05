## Customizations

Files customized in lender.briet.app (to keep in mind if ever merging in upstream lenny):

### Nginx config (outside lenny repo)
`/etc/nginx/sites-available/lenny`
`/etc/nginx/sites-available/lenny`
Both: add Certbot per https://github.com/ArchiveLabs/lenny/wiki/Custom-Domain-Setup-for-Lenny

### Inside lenny
`.env`
```
LENNY_PROXY=https://lender.briet.app
```

`reader.env`
```
NEXT_PUBLIC_MANIFEST_ALLOWED_DOMAINS=127.0.0.1,localhost,*.briet.app
```