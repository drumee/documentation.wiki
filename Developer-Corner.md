# How to install Drumee on local host.
**At the moment this setup is applicable only on Linux platform.**

- Check [dependencies and requirements](https://github.com/drumee/documentation/wiki/Dependencies-and-requirements)
- Install Docker Engine from [the offical documentation](https://docs.docker.com/engine/install/debian/)
- Download the docker compose template from [here](https://github.com/drumee/documentation/blob/main/templates/docker/devel-template.yaml)
- It's recommended to change your IP-V4 address (PRIVATE_IP) from DHCP to fixed, at least PRIVATE_IP must be added to the DNS list. 

![Here is an example](https://github.com/drumee/documentation/blob/main/images/private-ip4.png)

- Change the settings in the Docker Compose file. Pay attention to the variable PRIVATE_IP4. Set it to the value previously selected. This way, your Drumee server is also reachable through your LAN, if you have one. If PRIVATE_IP4 is not set,127.0.0.1 will be used as default.

Once you're done with the settings, create the container as follow.

```console
sudo docker compose -f devel-template.yaml up -d
```

You can follow the installation progress with 
```console
sudo docker logs --follow drumee-devel
```

Watch out the logs. If the installation went smoothly, you will see the link that provides admin password initialization.
If you missed out the logs.

```console
sudo docker exec drumee-devel cat /data/tmp/welcome.html
```

Once the installation successfully completed, you need to update domain name resolver. 
First, check that the local DNS has been properly setup and is running.

```console
dig local.drumee A @localhost
```
You should see the response like extract below.
...
;; ANSWER SECTION:
local.drumee.		60	IN	A	PRIVATE_IP4
...

Restart your network manager or reboot to take the changes into account.

# How to contribute to Drumee Team

## Backend

```console
git clone git@github.com:drumee/server-team.git
cd server-team && npm i
```

After installation, a directory named .dev-tools.rc
Get into the directory and change env variables accordingly to your environment
```console
cd .dev-tools.rc
vi devel.sh

```
Now, yo can start playing
```console
cd ..
npm run dev

```

The server source is now sent to the Drumee Runtime environment inside the container space.
Now you need to add a backend endpoint. To do that, get into the drumee-dev container

```console
sudo docker exec -it drumee-dev bash

```
While staying inside the container

```console
cd /mnt/devel/server
npm run add-dev-endpoint
service nginx reload
drumee start devel
drumee start devel/service
```
Check everything is fine
```console
drumee list
```
You should see all Drumee processes 

There are here two endpoint: main and devel.
Main endpoint is reachable through /-/
Devel endpoint is reachable through /-/devel/
Endng slash matters

If you need more details about endpoint concept, head to this [page](https://github.com/drumee/sdk/wiki)

Check server logs with 
```console
drumee log devel
```

```console
drumee log devel/service
```

## Frontend 

```console
git clone git@github.com:drumee/ui-team.git
cd ui-team && npm i
```
After installation, a directory named .dev-tools.rc
Get into the directory and change env variables accordingly to your environment
```console
cd .dev-tools.rc
vi devel.sh

```
Now, yo can start playing
```console
cd ..
npm run dev

```
