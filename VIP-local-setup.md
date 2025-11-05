# VIP local setup

That paper explains how to setup VIP in a local environnement, and how to connect the VIP instance to the local Shanoir.

## VIP installation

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
      "url": "https://shanoir-ng-nginx/auth/realms/shanoir-ng";
    }
  ]
}
```
3. Ensure that at the bottom of the /vip/.vip/vip.conf, keycloak.active is set to True.
4. Connect to the VIP DB with "./mariadb/bin/mariadb vip" from /vip.
5. Run that command : 
```
INSERT INTO VIPExternalPlatforms
    (identifier, type, description, url, upload_url, keycloak_client_id, refresh_token_url)
    VALUES
    ('local', 'SHANOIR', 'Shanoir local',
     'https://shanoir-ng-nginx', 'https://upload-shanoir-ng-nginx', 'shanoir-uploader',
     'https://shanoir-ng-nginx/token');
```  
6. Modify the unique user present in VIPUsers table according to your Shanoir information (mail address must be synchronized). Your initial password is "admin", feel free to change it.

## Shanoir setup

At the bottom of the .env file of the shanoir-ng project, replace the VIP_URL_HOST value with the VIP container name, and turn VIP_URL_SCHEME from "https" to "http"
Unfortunately, changes in code managed by git (contrary to .env) are required (for the moment). Here they are :
- In the applications.yml of shanoir-ng-datasets module, replace vip:uri: with "${VIP_URL_SCHEME}://${VIP_URL_HOST}:8080/rest" with qutoes included (we can not add :8080 directly in the .env file due to syntax rules).
- Create a client for the service-account client in Keycloak
- In the KeycloakUtil.java, in the getKeycloakHeader() method, add the line below (it might change in the futur, I did not achieve to connect without apikey yet): 
```
headers.add("apikey",  String.valueOf(XXX));
```
where XXX is the value of your VIP API key. It's accessible here : 

<img width="365" height="944" alt="clipboard-import-2925090662" src="https://github.com/user-attachments/assets/75f0b584-d355-4487-8149-ef0b34c047cd" />

## How to set up pipeline


