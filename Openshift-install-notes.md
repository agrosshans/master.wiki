# Openshift install notes


Table 1. Individual Component Playbook Run Order
Playbook Name	File Location
Health Check

>/usr/share/ansible/openshift-ansible/playbooks/openshift-checks/pre-install.yml

Node Bootstrap

>/usr/share/ansible/openshift-ansible/playbooks/openshift-node/bootstrap.yml

etcd Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-etcd/config.yml

NFS Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-nfs/config.yml

Load Balancer Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-loadbalancer/config.yml

Master Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-master/config.yml

Master Additional Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-master/additional_config.yml

Node Join

>/usr/share/ansible/openshift-ansible/playbooks/openshift-node/join.yml

GlusterFS Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-glusterfs/config.yml

Hosted Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-hosted/config.yml

Monitoring Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-monitoring/config.yml

Web Console Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-web-console/config.yml

Metrics Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-metrics/config.yml

Logging Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-logging/config.yml

Prometheus Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-prometheus/config.yml

Availability Monitoring Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-monitor-availability/config.yml

Service Catalog Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-service-catalog/config.yml

Management Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-management/config.yml

Descheduler Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-descheduler/config.yml

Node Problem Detector Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-node-problem-detector/config.yml

Autoheal Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-autoheal/config.yml


### list docker images

>docker images

### tail docker logs

>docker ps -a
>docker logs -f --tail 10 6bc3af250e69