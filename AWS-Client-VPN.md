The client VPN allows remote workers to access private resources inside a VPC. It can also be configured to provide a static IP address that can be used for IP filtering.

The docs leave some detail out that led to frustration when trying to setup a VPN.


Following [this guide](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-getting-started.html), sets up a basic VPN but waves over some detail.

## Creating Certificates
Creating certificates can be done using [this guide](https://repost.aws/knowledge-center/client-vpn-tls-certificates?sc_channel=sm&sc_campaign=Support&sc_publisher=REDDIT&sc_country=global&sc_geo=GLOBAL&sc_outcome=AWS%20Support&sc_content=Support&trk=Support&linkId=233804721).
Some helpful hints:
- The CN for the CA and certificates does not need to be real e.g. `myvpn.company.domain`
- In order to use the certificates with the VPN, you'll need a domain. The guide doesn't specify one for the server but you should replace `./easyrsa build-server-full server nopass` -> `./easyrsa build-server-full myvpn.server.company.domain nopass`
- When importing the certificate, import the full certificate not just the section between the `--BEGIN CERTIFICATE--` `--END CERTIFICATE--` tags. That mistake cost me hours.
- Include the CA cert in the optional chain field or the downloaded openvpn config will include the wrong value.

## Providing a static IP for egress
When connecting to the internet, you can assume the IP of the NAT gateway used for egress following [this guide](https://repost.aws/knowledge-center/client-vpn-static-ip-address).

It basically means going through a private subnet with an internet gateway, rather than a public subnet. Doing this, I would get a dynamically assigned IP