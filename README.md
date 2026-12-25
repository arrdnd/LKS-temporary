### 1. Package & Depedencies
- postfix
- postfix-ldap
- dovecot-core
- dovecot-imapd
- dovecot-pop3d
- dovecot-lmtpd
- dovecot-ldap
- ldap-utils

### User for manage Mailbox & Directory
- `groupadd -g 5000 vmail`
- `useradd -u 5000 -g vmail -d /var/vmail -m -s /usr/sbin/nologin vmail`
- `mkdir -p /var/vmail/popohdata.id/{ahmad,citra}/Maildir/{cur,new,tmp}`
- `chown -R 5000:5000 /var/vmail`
- `chmod -R 770 /var/vmail`
