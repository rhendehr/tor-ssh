# Self-healing SSH over Tor network

* Run this compose.
* Get the contents of `/var/lib/tor/ssh/hostname` from `tor`
* Connect with ssh to hostname.onion:9022

## How to configure ssh

* Let's assume you have running tor on `127.0.0.1:9050`. Then put this lines into `.ssh/config`

```
Host tor-ssh
    Hostname your-contents-of-the-var-lib-tor-ssh-hostname.onion
    Port 9022
    ProxyCommand connect -a none -S 127.0.0.1:9050 %h %p
    User root
```

Or if you have `nc` and don't have `connect`

```
Host tor-ssh
    Hostname your-contents-of-the-var-lib-tor-ssh-hostname.onion
    Port 9022
    ProxyCommand nc -x 127.0.0.1:9050 -X 5 %h %p
    User root
```

Then just `ssh tor-ssh`

## Details

* containers are based on ubuntu and not minified
* ssh is running in network-mode host for you to be able to ssh to the host with `ssh localhost` (if you have ssh running on the host machine)
* ssh is running with `.ssh` folder of the current user mounted inside. If there are any authorized_keys, they will be accepted.
