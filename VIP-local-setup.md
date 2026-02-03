# VIP local setup

That paper explains how to setup VIP in a local environnement, and how to connect the VIP instance to the local Shanoir.

## VIP installation

The idea will be to add the vip docker management into the shanoir docker-compose.yml.

Please, pay attention to that to ensure those changes are not pushed to the develop branch (you can add all of them in the .gitignore) : 
    - Create a new /docker-compose/Dockerfile called /docker-compose/Dockerfile.vip
    - Create a new /docker-compose.yml called docker-compose-vip.yml
    - Create a directory /docker-compose/vip

For the Dockerfile.vip, copy : 

``` Dockerfile
################ VIP ###############################################################

FROM viplatform/vip-portal as vip

COPY vip/entrypoint      /usr/bin/

COPY --link vip/vip-oidc.json /vip/.vip/vip-oidc.json
COPY --link vip/vip.conf /vip/.vip/vip.conf

RUN mv /vip/storage/workflows/SharedData/groups/g1 /vip/storage/workflows/SharedData/groups/local
RUN mkdir /vip/storage/workflows/SharedData/groups/local/boutiques && mkdir /vip/storage/workflows/SharedData/groups/local/inputs

ENTRYPOINT ["/bin/entrypoint.sh"]
```


## VIP configuration

Now that your VIP container is running, you have to configure it. You can find an additional doc from VIP [here](https://github.com/virtual-imaging-platform/VIP-portal/wiki/External-platforms).

1. Create file /vip/.vip/vip-oidc.json.
2. Insert into it : 
```
{
  "servers": [
    {
      "url": "http://shanoir-ng-nginx/auth/realms/shanoir-ng";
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


