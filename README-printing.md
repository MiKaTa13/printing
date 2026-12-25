## Printig on OpenBSD with lpd (no CUPS)

enanle lpd daemon `doas rcctl enable lpd`

and start it `doas rcctl start  lpd`

edit [/etc/printcap](/files/printcap)

*make two directories*
`doas mkdir -p /var/spool/output/hl2375dw /var/spool/output/hl2375dw-raw`

*change owner*
`doas chown -R daemon:daemon /var/spool/output/hl2375dw /var/spool/output/hl2375dw-raw`

*install* [gs-hl2375dw](/files/gs-hl2375dw)
in /usr/local/libexec/ directory and `chmod 0555` and change owner to 'root:bin' 
