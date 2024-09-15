## Installation in Ubuntu

As per the instructions in `https://docs.strongswan.org/docs/5.9/install/install.html`

Configure to load the required modules at boot time, adding the following list to `/etc/modules`

```
ah4
ah6
esp4
esp6
xfrm4_tunnel
xfrm6_tunnel
xfrm_user
ip_tunnel
tunnel
tunnel6
xfrm4_mode_tunnel
xfrm6_mode_tunnel
```

Install the packages

```
sudo apt-get install strongswan

sudo apt remove strongswan-starter strongswan-charon
sudo apt install charon-systemd strongswan-swanctl
```

## Configuration

`https://docs.strongswan.org/docs/6.0/config/IKEv2.html#_site_to_site`
`https://wiki.strongswan.org/projects/strongswan/wiki/Fromipsecconf`



