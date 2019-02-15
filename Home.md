# Cookbook style recipes for PKS related topics. 
Single page to make search and fine easier.

## # PKS Operations

pks login -a pks.corp.local -u pks-admin -p VMware1! --skip-ssl-validation  
pks create-cluster my-cluster --external-hostname my-cluster.corp.local --plan small  

pks get-credentials my-cluster  
kubectl create ns planespotter  

kubectl config set-context my-cluster --namespace planespotter  

## # Some helper/troubleshooting notes.

### 1) PKS login issues
1.1) login doesn't work. Says credentials were rejected, please try again.  
Use UAAC to check the user and password.  
on the OpsMan VM (ssh login ubuntu, VMware1!),  
uaac target https://pks.corp.local:8443 --skip-ssl-validation  
uaac token client get admin -s <token from OpsMan->PKS Tile->Credentials->Pks Uaa Management Admin Client>

## 2) PKS health

From opsman vm,  
setup bosh target/director url  
bosh instances --ps  

## 3) BOSH access and commands
Access Bosh from opsman,  
credentials in OpsMan UI  
setup Bosh director env and ca cert location (in .profile)  
do Bosh login  
alias the env  

bosh alias-env my-bosh  
bosh alias-env my-bosh -e 172.31.0.2 --ca-cert /var/tempest/workspaces/default/root_ca_certificate  

bosh tasks --recent  

