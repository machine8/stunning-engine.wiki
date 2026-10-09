```
conf=/etc/sssd/sssd.conf

set_opt() {
  if grep -qE "^[[:space:]]*$1[[:space:]]*=" "$conf"; then
    sed -i -E "s|^[[:space:]]*$1[[:space:]]*=.*|$1 = $2|" "$conf"
  else
    sed -i "/^\[domain\//a $1 = $2" "$conf"
  fi
}

set_opt use_fully_qualified_names False
set_opt dns_resolver_timeout 10
set_opt ad_gpo_ignore_unreadable True

systemctl restart sssd
```