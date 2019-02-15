Welcome to the PKS-Ninja wiki!

Some helper/troubleshooting notes.

1) PKS login doesn't work. Says credentials were rejected, please try again.
Use UAAC to check the user and password.
on the OpsMan VM (ssh login ubuntu, VMware1!),
uaac target https://pks.corp.local:8443 --skip-ssl-validation
uaac token client get admin -s <token from OpsMan->PKS Tile->Credentials->Pks Uaa Management Admin Client>

2) PKS health

From opsman vm, 

setup bosh target/director url

bosh instances --ps

