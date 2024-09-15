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

Configuration file in `/etc/swanctl/conf.d/gce.conf`

```
connections {
	gce {
		remote_addrs = 34.175.5.207 # The IP address of the cloud VPN gateway
		local_addrs = 192.168.1.48  # The IP address of the interface of the strongswan computer, before NAT
		local {
			auth = psk
			id = 83.33.116.229  # The public IP address of the on-premise network, after NAT
		}
		remote {
			auth = psk
			id = 34.175.5.207   # The IP address of the cloud VPN gateway
		}
		children {
			net-net {
				local_ts = 192.168.1.0/24  # Local address pool
				remote_ts = 10.0.1.0/24    # Cloud VPN address pool
				start_action = start
				dpd_action = start
			}
		}
		version = 2
		mobike = no
		reauth_time = 10800
		proposals = aes256gcm16-sha512-modp4096
	}		
}

secrets {
	ike {
		id = 34.175.5.207  # The IP address of the Cloud VPN gateway
		secret = "secret"  # The shared secret
	}
}
```

## Logging

```
journalctl -u strongswan
```



