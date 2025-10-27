# VIP local setup

That paper explains how to setup VIP in a local environnement, and how to connect the VIP instance to the local Shanoir.

## VIP installation

First of all, you need to pull the VIP docker image and build/run it. You can have access to the VIP doc [here](https://hub.docker.com/r/viplatform/vip-portal). More images version [here](https://hub.docker.com/r/viplatform/vip-portal/tags).

Please, pay attention to : 
- VIP and Shanoir keycloak share the same 8080 port. It's not an issue in the docker context, but when you're trying to communicate with the container from your host. Try to add "-p XXXX:8080" to your run command (I personally use 8020).
- In some docker configuration, you can lose your volumes with a "docker rm" command. Feel free to make a dump of the VIP DB in case of volumes loss. vip-oidc
- To let VIP communicate with Shanoir, both have to be in the same docker network. You have to add "--network shanoir-ng_shanoir_ng_network" to the run command.

## VIP configuration

Now that your VIP container is running, you have to configure it. You can find an additional doc from VIP [here](https://github.com/virtual-imaging-platform/VIP-portal/wiki/External-platforms).

1. Create file /vip/.vip/vip-oidc.json.
2. Insert into it : 
```
{
  "servers": [
    {
      "url": "https://shanoir-ng-nginx"
    }
  ]
}
```






  