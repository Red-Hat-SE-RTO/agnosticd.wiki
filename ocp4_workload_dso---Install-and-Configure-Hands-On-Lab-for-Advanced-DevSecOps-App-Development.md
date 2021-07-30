### If you are using an RHPDS box these steps may be skipped
**Github repo location**
* https://github.com/Red-Hat-SE-RTO/agnosticd/tree/ocp4_workload_dso/ansible/roles_ocp_workloads/ocp4_workload_dso

**Jumpbox Requirements**

**If you are running in AWS**
* Create RHEL 8.x bastion host on AWS
* assign route53 name to the server. `EAXMPLE:  bastion.devsecops.example.opentlc.com`
* follow the commands below 

```
curl -OL https://gist.githubusercontent.com/tosin2013/ae925297c1a257a1b9ac8157bcc81f31/raw/142d8dd142b031d59c14a7a7ad6f3000ad775453/configure-rhel8.x.sh
chmod +x configure-rhel8.x.sh
./configure-rhel8.x.sh
```

**Install pip packages**
```
sudo dnf install python3-pip
sudo pip3 install kubernetes openshift
```

**On AWS**
```
sudo pip3 install ansible
```
**On standard machine**
```
sudo subscription-manager repos --enable ansible-2.9-for-rhel-8-x86_64-rpms
sudo dnf install ansible -y
```

**Install packages required for ansible playbooks**
```
ansible-galaxy collection install community.kubernetes
sudo ansible-galaxy collection install community.kubernetes
```

**Install OpenShift CLI**
```
curl -OL https://raw.githubusercontent.com/tosin2013/openshift-4-deployment-notes/master/pre-steps/configure-openshift-packages.sh
chmod +x configure-openshift-packages.sh
./configure-openshift-packages.sh -i
```

**Login to Openshift cluster as root**
```
sudo su - root

oc login -u kubeadmin -p password --server=https://api.devsecops.example.opentlc.com:6443
```

**Provision user accounts**
```
#!/bin/bash 
PASSWORDFILE=passwordFile
PASSWORD=openshift
USERNAME=user
if [ -f "/tmp/${PASSWORDFILE}" ] || [ -r "/tmp/${PASSWORDFILE}.cleartext" ]
then 
  echo "/tmp/${PASSWORDFILE} or /tmp/${PASSWORDFILE}.cleartext exists. Quitting.."
  exit
fi
touch "/tmp/${PASSWORDFILE}"
touch "/tmp/${PASSWORDFILE}.cleartext"

for (( c=1; c<=5; c++ ))
do  
   htpasswd -B -b /tmp/${PASSWORDFILE} ${USERNAME}${c} ${PASSWORD}
echo -e "${USERNAME}${c}  ${PASSWORD}" >> /tmp/${PASSWORDFILE}.cleartext
done

$ oc create secret generic openshift-oauth-user-credentials --from-file=htpasswd=/tmp/passwordFile  -n openshift-config
```

**Configure users on bastion Host**
```
#!/bin/bash
set -xe
if [ -z $1 ];
then 
  echo "Please pass user to be created."
  echo "USAGE: $@ username"
  exit 1
fi

USER=user
for (( c=1; c<=5; c++ ))
do 
    if getent passwd ${USERNAME}${c} > /dev/null 2>&1; then
        echo "${USERNAME}${c} exists"
    else
        echo "${USERNAME}${c} does not exist"
        useradd ${USERNAME}${c}
        passwd ${USERNAME}${c}
    fi

    usermod -aG wheel ${USERNAME}${c}
    echo "${USERNAME}${c} ALL=(root) NOPASSWD:ALL" | tee -a /etc/sudoers.d/${USERNAME}${c}
    chmod 0440 /etc/sudoers.d/${USERNAME}${c}
done
```

**Configure htpasswd for local-user accounts**
```
#!/bin/bash
PROVIDER_NAME=local-users
cat >htaccess-provider.yml<<YAML
apiVersion: config.openshift.io/v1
kind: OAuth
metadata:
  name: cluster
spec:
  identityProviders:
  - name: $PROVIDER_NAME
    mappingMethod: claim
    type: HTPasswd
    htpasswd:
      fileData:
        name: openshift-oauth-user-credentials
YAML


oc apply -f htaccess-provider.yml

```

### Run playbook
#### From Jumpbox
**Deploy a Workload with the `ocp4_workload_dso` playbook [Mostly for testing]**
```
GUID=raleigh-fb78
NUM_USERS=3
DOMAIN="$GUID.openshiftworkshop.com"
SSH_PRIVATE_KEY="id_rsa"
SSH_USER="ec2-user"
TARGET_HOST="bastion.$DOMAIN"
WORKLOAD="ocp4_workload_dso"
# Retrieve QUAY password here: https://access.redhat.com/solutions/3533201
QUAY_PULL_USERNAME=UPDATE_ME
QUAY_PULL_PASSWORD=UPDATE_ME

# a TARGET_HOST is specified in the command line, without using an inventory file
ansible-playbook -i ${TARGET_HOST}, ./configs/ocp-workloads/ocp-workload.yml \
                 -e"ansible_ssh_private_key_file=~/.ssh/${SSH_PRIVATE_KEY}" \
                 -e"ansible_user=${SSH_USER}" \
                 -e"ansible_python_interpreter=/opt/virtualenvs/k8s/bin/python" \
                 -e"ocp_workload=${WORKLOAD}" \
                 -e"ocp4_dso_guid=${GUID}" \
                 -e"ocp4_dso_domain=${DOMAIN}" \
                 -e"ocp4_dso_user_count=${NUM_USERS}" \
                 -e"ocp4_dso_quay_pull_user=${QUAY_PULL_USERNAME}" \
                 -e"ocp4_dso_quay_pull_password=${QUAY_PULL_PASSWORD}" \
                 -e"ACTION=create"
```

**To Delete an environment**

```
GUID=raleigh-fb78
NUM_USERS=3
DOMAIN="$GUID.openshiftworkshop.com"
SSH_PRIVATE_KEY="id_rsa"
SSH_USER="ec2-user"
TARGET_HOST="bastion.$DOMAIN"
WORKLOAD="ocp4_workload_dso"
# Retrieve QUAY password here: https://access.redhat.com/solutions/3533201
QUAY_PULL_USERNAME=UPDATE_ME
QUAY_PULL_PASSWORD=UPDATE_ME

# a TARGET_HOST is specified in the command line, without using an inventory file
ansible-playbook -i ${TARGET_HOST}, ./configs/ocp-workloads/ocp-workload.yml \
                 -e"ansible_ssh_private_key_file=~/.ssh/${SSH_PRIVATE_KEY}" \
                 -e"ansible_user=${SSH_USER}" \
                 -e"ansible_python_interpreter=/opt/virtualenvs/k8s/bin/python" \
                 -e"ocp_workload=${WORKLOAD}" \
                 -e"ocp4_dso_guid=${GUID}" \
                 -e"ocp4_dso_domain=${DOMAIN}" \
                 -e"ocp4_dso_user_count=${NUM_USERS}" \
                 -e"ocp4_dso_quay_pull_user=${QUAY_PULL_USERNAME}" \
                 -e"ocp4_dso_quay_pull_password=${QUAY_PULL_PASSWORD}" \
                 -e"ACTION=remove"
```


#### From Ansible tower

**Ansible tower inventory settings for Agnosticd**
* SCM URL: `https://github.com/Red-Hat-SE-RTO/agnosticd`. 
* Branch: `ocp4_workload_dso`
![](https://i.imgur.com/MruIcda.png)

**Ansible tower template**
![](https://i.imgur.com/rJvkE1i.png)

**Ansible tower Deployment Variable**
```
---
bastion_internal: 34.243.1.29
ocp_username: kubeadmin
ansible_user: "ec2-user"
ansible_ssh_private_key_file: "/tmp/openaws.pem"
ocp_workload: ocp4_workload_dso
ocp4_dso_guid: "devsecops"
ocp4_dso_domain: "devsecops.guid.example.com"
ocp4_dso_user_count: "5" 
ocp4_dso_quay_pull_user: "changeme"
ocp4_dso_quay_pull_password: "changeme"
ACTION: "create"
# Quay operator subscription channel
ocp4_dso_quay_channel: "quay-v3.5"

# Quay operator csv
ocp4_dso_quay_csv: "quay-operator.v3.5.4"
```

**To Delete environment Variables**
```
---
bastion_internal: 34.243.1.29
ocp_username: kubeadmin
ansible_user: "ec2-user"
ansible_ssh_private_key_file: "/tmp/openaws.pem"
ocp_workload: ocp4_workload_dso
ocp4_dso_guid: "devsecops"
ocp4_dso_domain: "devsecops.guid.example.com"
ocp4_dso_user_count: "5" 
ocp4_dso_quay_pull_user: "changeme"
ocp4_dso_quay_pull_password: "changeme"
ACTION: "remove"
# Quay operator subscription channel
ocp4_dso_quay_channel: "quay-v3.5"

# Quay operator csv
ocp4_dso_quay_csv: "quay-operator.v3.5.4"
```