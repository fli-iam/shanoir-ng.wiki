# VIP local setup

That paper explains how to setup VIP in a local environnement, and how to connect the VIP instance to the local Shanoir.

## VIP installation

The idea will be to add the vip docker management into the shanoir docker-compose.yml.

Please, pay attention to that to ensure those changes are not pushed to the develop branch (you can add all of them in the .gitignore) : 
    - Create a new /docker-compose/Dockerfile called /docker-compose/Dockerfile.vip
    - Create a new /docker-compose.yml called docker-compose-vip.yml and copy the docker-compose.yml into it.
    - Create a directory /docker-compose/vip

For the Dockerfile.vip, copy: 

<details>
<summary><i><b>Dockerfile.vip code</b></i></summary>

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
</details>

For the docker-compose-vip.yml, add "vip:" in the "volumes:" part at the bottom to create a permanent vip volume, then add: 

<details>
<summary><i><b>docker-compose-vip.yml code</b></i></summary>

``` yml
  vip:
    container_name: "vip"
    build:
      context: docker-compose
      dockerfile: Dockerfile.vip
      target: vip
    volumes:
      - [path/to/some/work/directories]/VIP/vipvolume/outputs:/vip/storage/outputs
      - [path/to/some/work/directories]/VIP/vipvolume/inputs:/vip/storage/workflows/SharedData/groups/local/inputs
      - [path/to/some/work/directories]/VIP/vipvolume/boutiques:/vip/storage/workflows/SharedData/groups/local/boutiques
      - certificate-share-data:/usr/share/pki/ca-trust-source/anchors:ro
      - vip:/vip/data
    stdin_open: true
    tty: true
    networks:
      - shanoir_ng_network
    ports:
      - "8021:8080"
      - "8022:443"
```
</details>

Then, in the /docker-compose/vip directory, create: 

-A file named vip-oidc.json, and fill it with: 
<details>
<summary><i><b>vip-oidc.json</b></i></summary>

``` json
{
  "servers": [
    {
      "url": "https://shanoir-ng-nginx/auth/realms/shanoir-ng"
    }
  ]
}

```
</details>
-A file named vip.conf, and fill it with: 
<details>
<summary><i><b>vip.conf code</b></i></summary>

```
# This is a template for the vip.conf file. This should be changed for any new vip installation

host.url = https://localhost
dev = True

# Admin information
admin.first.name = admin
admin.last.name = test
admin.email = admin@example.com
admin.institution = 
admin.phone = 
admin.pass = admin

# VIP internal config
simulation.max.beginner = 1
simulation.max.platfrom = 35
account.undesiredEmailDomains =
account.undesiredCountries =
last.publication.update = 6
ssh.publickey = TOCHANGE

# Gatelab Application config
appletGatelab.classes = GateLab
appletGatelabTest.classes = GateLab Test

# SAML config
#saml.trustedcertificate.ISSUERTOCHANGE = PATH_TO_CERT
#saml.accounttype = TOCHANGE

# Boutiques config for import and publication
boutiques.upload.repository = /tmp/boutiques-cache
boutiques.application.rootFolder = /vip/Support (group)/Applications
boutiques.application.requirements =
publication.system-command = bosh publish --no-int $FILE

# External Storage : Girder
girder.token.duration-in-days = 1.0

# VO config
vo.name = biomed
vo.root = /workflows/SharedData

# Grida / DFC config
execution.input.local-files = True
grida.server.host = localhost
grida.server.port = 9006
datamanager.path = /vip/grida
datamanager.users.home = /workflows/SharedData/users
datamanager.users.home.alternative =
datamanager.groups.home = /workflows/SharedData/groups
datamanager.groups.home.alternative =

# MyProxy config
myproxy.host = localhost
myproxy.port = 9999
myproxy.user =
myproxy.pass =
myproxy.lifetime = 86400
myproxy.min.hours = 0
myproxy.enabled = false

# Mail config
sma.enabled = False
sma.host = localhost
sma.port = 8084

# Simulation runtime information
workflows.directory = /workflows
workflows.db.host = localhost
moteurlite.enabled = True
moteur.rest.enabled = true
moteur.rest.password = pass

# Truststore file
truststore.file =
truststore.password = changeit

# Other Config (seems unused)
cas.url = DEPRECATED

apache.host = localhost
apache.ssl.port = 80

# Error cases

# EGI OIDC client
oidc.egi.client_id=TOCHANGE
oidc.egi.client_secret=TOCHANGE
oidc.egi.redirect_uri=https://localhost/login/oauth2/code/egi
oidc.egi.authorization_uri=https://aai.egi.eu/oidc/authorize
oidc.egi.token_uri=https://aai.egi.eu/oidc/token
oidc.egi.user_info_uri=https://aai.egi.eu/oidc/userinfo
oidc.egi.jwk_set_uri=https://aai.egi.eu/oidc/jwk

keycloak.active = True

cors.autorized-domains=https://shanoir-ng-nginx

# General info stuff
carmin.platform.name=VIP-dev
carmin.platform.description= Virtual Imaging Platform - Developer instance
carmin.platform.supported_transfer_protocols=HTTPS
carmin.platform.supported_modules=PROCESSING,DATA
carmin.platform.default_limit_list_execution=500
carmin.platform.unsupported_methods=playExecution
carmin.platform.supported_API_Version=0.3
carmin.platform.email=vip-support@creatis.insa-lyon.fr

carmin.platform.error_codes_and_message=

# Authentication stuff
carmin.authentication.apikey.header.name=apikey
carmin.authentication.apikey.generate_new_key_on_each_authentication=false

# DATA stuff
carmin.data.path.download=/path
carmin.data.mime_type.directory=text/directory
carmin.data.mime_type.default=application/octet-stream
carmin.data.download.retry=2
carmin.data.download.timeout=45
carmin.data.max_size=15000000

# Pipeline stuff
carmin.processing.pipelines.whitelist=

# Shanoir exeption on API to create account
shanoir.host.ip=127.0.0.1
```
</details>
-A file named entrypoint, and fill it with : 
<details>
<summary><i><b>entrypoint code</b></i></summary>

``` bash
#!/bin/bash

update-ca-trust

shutdown() {
    echo "Shutting down gracefully..."
    exit 0
}

trap shutdown SIGTERM SIGINT

echo "Container running..."
while true; do
    sleep 1 &
    wait $!
done
```
</details>

## VIP configuration

Now that your VIP container is running, you have to configure it. You can find an additional doc from VIP [here](https://github.com/virtual-imaging-platform/VIP-portal/wiki/External-platforms).

1. Connect to the VIP DB with "./mariadb/bin/mariadb vip" from /vip.
2. Run that command : 
```
INSERT INTO VIPExternalPlatforms
    (identifier, type, description, url, upload_url, keycloak_client_id, refresh_token_url)
    VALUES
    ('local', 'SHANOIR', 'Shanoir local',
     'https://shanoir-ng-nginx/shanoir-ng/datasets/carmin-data/path', 'https://shanoir-ng-nginx/shanoir-ng/import/carmin-data/ ', 'shanoir-uploader',
     'https://shanoir-ng-nginx/auth/realms/shanoir-ng/protocol/openid-connect/token');
```  
3. Modify the unique user present in VIPUsers table according to your Shanoir information (mail address must be synchronized). Your initial password is "admin", feel free to change it.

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


