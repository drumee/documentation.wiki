# How to install Drumee on local host.
**At the moment this setup is applicable only on Linux platform.**

- Check [dependencies and requirements](https://github.com/drumee/documentation/wiki/Dependencies-and-requirements)
- Install Docker Engine from [the offical documentation](https://docs.docker.com/engine/install/debian/)
- Download the docker compose template from [here](https://github.com/drumee/documentation/blob/main/templates/docker/devel-template.yaml)
- Change the settings in the Docker Compose file. In particular, you would have to set PRIVATE_IP4 to the one assigned to your Linux box. This way, your Drumee server is also reachable through your LAN, if you have one. If PRIVATE_IP4 is not set,localhost will be used as default.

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
sudo docker exec perdrix cat /data/tmp/welcome.html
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

Now, we need to tell our localhost that we have a local DNS, which should be considered as the first one to dig from.

```console
sudo vi /etc/dhcp/dhclient.conf
```
Uncomment the line *prepend domain-name-servers 127.0.0.1* to register our local DNS as a nameserver. You may replace 127.0.0.1 by  PRIVATE_IP4, with being your private IP4 address. In that case, you may need to declare this address a fixed, so that your DNS server will be reachable from your LAN as well.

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
