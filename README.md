# Hoffmann Family Home Lab

## About
**Domain:** the-hoffmanns.org  
**Home Network** IP: 52.144.113.103

## Hosts
| Hostname | Internal IP   | Services            | OS             | Hardware       |
|----------|---------------|---------------------|----------------|----------------|
| gideon   | 192.168.4.137 | k3s control plane   | Ubuntu Server  |                |
| grist    | 192.168.4.139 | Storage             | OpenMediaVault |                |
| ajani    | 192.168.4.140 | Lucas's server      | Ubuntu Server  |                |
| vivien   | 192.168.4.156 | k3s worker          | Ubuntu Server  |                |
| garruk   | 192.168.4.185 | k3s worker          | Ubuntu Server  |                |
| venser   | 192.168.4.54  | DNS                 | Debian         | Libre v2       |

## Instructions
### Joining to Domain
1. Make sure the following are installed: sssd sssd-tools libnss-sss libpam-sss
2. Create /etc/sssd/sssd.conf (see repo copy)
3. chmod 600 /etc/sssd/sssd.conf
4. systemctl enable sssd
5. systemctl start sssd
6. Grant sudo to any necessary users: sudo usermod -a -G sudo zack

## Config Details
### Google Home
Project ID: device-management-518522
Device Access Project ID: fa4ce733-c966-4a4a-85f8-6c3d7f3989b0
Client ID: 689358907151-pj0juebublpu0v863bpuf8l0n7cf793n.apps.googleusercontent.com
Client Secret: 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

## TODOs
- [x] Set up DNS on venser
- [x] Clean up DNS/hostnames on all machines
- [x] Finish setting up grist
- [X] Set up local admin accounts on all servers
- [X] Set up OpenLDAP on venser
- [X] Set up LDAP sssd on grist and sync vaulthome ownership
- [X] Mount grist storage on other machines
- [X] Set up all machines (excl. ajani) to use OpenLDAP for auth
- [X] Back up garruk to grist
- [X] Redo garruk as kube machine
- [X] Set up dummy webapp on garruk
- [X] Port forward 80 and 443 to garruk, confirm dummy webapp ingress
- [X] Move LetsEncrypt to garruk (k8s)
- [X] Set up SSL share on grist
- [X] Move Homebridge to garruk (k8s)
- [X] Move Jellyfin videos to grist
- [X] Move Jellyfin to garruk (k8s)
- [X] Set up SSL certificate share
- [X] Update OpenLDAP to use SSL share
- [X] Back up gideon to grist
- [X] Redo gideon as k8s control plane and worker
- [X] Add garruk to k8s cluster as worker only
- [X] Back up vivien to grist
- [X] Redo vivien as k8s worker
- [X] lucas
- [X] Automatic backup
- [X] Automatic palworld restart
- [X] Password vault
- [X] RAM boost
- [X] Pelican Panel
- [X] Pelican NFS Share
- [X] Pelican storage class (storage class name "nfs-games")
- [X] Pelican K8s
- [X] Minecraft