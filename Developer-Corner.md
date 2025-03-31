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