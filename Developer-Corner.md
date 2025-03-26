# How to install Drumee on local host.
**At the moment this setup is applicable only on Linux platform.**

- Check [dependencies and requirements](https://github.com/drumee/documentation/wiki/Dependencies-and-requirements)
- Install Docker Engine from [the offical documentation](https://docs.docker.com/engine/install/debian/)
- Install Docker Compose Plugin from [this page](https://docs.docker.com/compose/install/linux/)
- Download the docker compose template from [here](https://github.com/drumee/documentation/blob/main/templates/docker/devel-template.yaml)
- Optionally change the settings in the Docker Compose file. In particular, you can set a private IP address so that your Drumee server is also reachable through your LAN, if you have one.

```console
sudo docker compose -f devel-template.yaml up -d
```

You can follow the installation progress with 
```console
sudo docker logs --follow drumee-devel
```

Once the installation complted, you'll receive the addmin password reset link at the provide email address.

If you missed the email thiis command will show the link to set the admin password. 
```console
sudo docker exec perdrix cat /data/tmp/welcome.html
```