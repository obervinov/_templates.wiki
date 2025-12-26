### ClickHouse
#### Testing cluster
```bash
# ClickHouse cluster variables
CH_USER=<username>
CH_PASSWORD=<password>
CH_HOST=<clickhouse_host>
CH_PORT=9000

# Check ClickHouse connection
clickhouse-client --host $CH_HOST --port $CH_PORT --user $CH_USER --password $CH_PASSWORD --query "SELECT 1;"

# MergeTree and replication
clickhouse-client --host $CH_HOST --port $CH_PORT --user $CH_USER --password $CH_PASSWORD --query "CREATE TABLE test ON CLUSTER default (id UInt64, name String) ENGINE = ReplicatedMergeTree('/clickhouse/tables/{shard}/test', '{replica}') ORDER BY id;"
clickhouse-client --host $CH_HOST --port $CH_PORT --user $CH_USER --password $CH_PASSWORD --query "SELECT database, table, is_leader, total_replicas, active_replicas FROM system.replicas FORMAT PrettyCompact"

# ZooKeeper/Keeper
clickhouse-client --host $CH_HOST --port $CH_PORT --user $CH_USER --password $CH_PASSWORD --query "SELECT name, value, path FROM system.zookeeper WHERE path = '/' LIMIT 10 FORMAT PrettyCompact"

# Current metrics
clickhouse-client --host $CH_HOST --port $CH_PORT --user $CH_USER --password $CH_PASSWORD --query "SELECT metric, value FROM system.metrics WHERE metric IN ('Query', 'Merge', 'ReplicatedFetch', 'ZooKeeperSession') FORMAT PrettyCompact"

# Stuck mutations
clickhouse-client --host $CH_HOST --port $CH_PORT --user $CH_USER --password $CH_PASSWORD --query "SELECT database, table, mutation_id, command, is_done FROM system.mutations WHERE NOT is_done FORMAT PrettyCompact"

# Active merges
clickhouse-client --host $CH_HOST --port $CH_PORT --user $CH_USER --password $CH_PASSWORD --query "SELECT database, table, elapsed, progress FROM system.merges FORMAT PrettyCompact"

# Cluster status
clickhouse-client --host $CH_HOST --port $CH_PORT --user $CH_USER --password $CH_PASSWORD --query "SELECT host_name, port, errors_count, estimated_recovery_time FROM system.clusters FORMAT PrettyCompact"

# 1. HTTP health endpoint
curl -s "http://$CH_HOST:8123/ping"

# 2. Check replicas status via HTTP
curl -s "http://$CH_HOST:8123/replicas_status"
```

### Vault
#### Setup environment
```bash
echo "export VAULT_ADDR=http://vault.example.com" >> ~/.bashrc

# If the path of the oidc provider for authorization in the vault is different from the default one
echo "alias vault_login='vault login --method=oidc --path=keycloak'" >> ~/.bashrc
```
#### Client login
```bash
vault login --method=oidc
```

#### Create token
```bash
vault token create -policy=policy-name -display-name=display-policy-name -renewable=true
```

#### Create approle
```bash
vault list auth/approle/role
vault write auth/approle/role/k8s-approle role_name="k8s-approle" policies="vault-k8s" secret_id_num_uses=0 token_num_uses=0 token_type=default token_ttl=720h token_policies="vault-k8s" bind_secret_id=true token_no_default_policy=true
vault write auth/approle/role/k8s-approle/secret-id role_name="k8s-approle" metadata="k8s=k8s-vault"
```
#### Create jwt role
```bash
# Create jwt role for gitlab projects
vault write auth/jwt/role/vault-gitlab-role - <<EOF
{
  "role_type": "jwt",
  "policies": ["vault-gitlab-policy"],
  "token_explicit_max_ttl": 60,
  "user_claim": "user_email",
  "bound_claims": {
    "project_id": "1"
#    "namespace_path": "group1/project1"
#    "ref": "*",
#    "ref_type": "*"
  }
}
EOF
```
#### Work with PKI
```bash
# Get list with all certificates in pki
curl --silent --header "X-Vault-Token: ${VAULT_TOKEN}" --request LIST ${VAULT_ADDR}/v1/${PKI}/certs | jq .data.keys[]

# Get count certificates in pki
curl --silent --header "X-Vault-Token: ${VAULT_TOKEN}" --request LIST ${VAULT_ADDR}/v1/${PKI}/certs | jq .data.keys[] | wc -l

# Get body of pem by key serial
curl --silent --header "X-Vault-Token: ${VAULT_TOKEN}" --request GET ${VAULT_ADDR}/v1/${PKI}/cert/:serial/raw/pem

# Save pem by key serial in file
curl --silent --header "X-Vault-Token: ${VAULT_TOKEN}" --request GET ${VAULT_ADDR}/v1/${PKI}/cert/:serial/raw/pem --output /tmp/pem.pem

# Script for extraction metadata form certificates
keys=($(curl --header "X-Vault-Token: ${VAULT_TOKEN}" --request LIST ${VAULT_ADDR}/v1/${PKI}/certs | jq .data.keys[] | sed 's/"//g'))
for key in "${keys[@]}"
do
    key_file=$(echo $key | sed 's/://g')
    report_file="pki-report.txt"
    curl --silent --header "X-Vault-Token: ${VAULT_TOKEN}" --request GET ${VAULT_ADDR}/v1/${PKI}/cert/$key/raw/pem --output /tmp/$key_file.pem
    openssl x509 -in /tmp/$key_file.pem -noout -serial -startdate -enddate -subject >> $report_file
    echo "---" >> $report_file
    rm -f /tmp/$key_file.pem
done

# Cell tidy endpoint for cleanup old certificates
curl --header "X-Vault-Token: ${VAULT_TOKEN}" --request POST ${VAULT_ADDR}/v1/${PKI}/tidy --data @payload.json
cat payload.json 
{
  "tidy_cert_store": true,
  "tidy_revoked_certs": true,
  "safety_buffer": "24h"
}

# Configuration auto-tidy
curl --header "X-Vault-Token: ${VAULT_TOKEN}" --request POST ${VAULT_ADDR}/v1/${PKI}/config/auto-tidy --data @payload.json
cat payload.json 
{
  "enabled": true,
  "tidy_revoked_cert_issuer_associations": true,
  "tidy_cert_store": true,
  "tidy_revoked_certs": true,
  "safety_buffer": "24h"
}

# Get tidy status
curl --silent --header "X-Vault-Token: ${VAULT_TOKEN}" --request GET ${VAULT_ADDR}/v1/${PKI}/tidy-status

# Get configuration auto-tidy
curl --silent --header "X-Vault-Token: ${VAULT_TOKEN}" --request GET ${VAULT_ADDR}/v1/${PKI}/config/auto-tidy
```
#### Leases and tokens
```bash
# Get list with all leases
leases=($(vault list sys/leases/lookup/auth/ | grep -Ev "Keys|----"))
for item in "${leases[@]}"; do vault list $(echo "sys/leases/lookup/auth/"$item"login") | grep -Ev "Keys|----|no"; done

# Get list with all ttl accessors
accessors=($(vault list /auth/token/accessors | grep -Ev "Keys|----")) && for item in "${accessors[@]}"; do vault token lookup -accessor $item | grep "ttl                 "; done

```
#### Injector for kubernetes
1. Enable and configure kubernetes auth in vault
```bash
# Enable auth method
vault auth enable kubernetes

# Create config for auth method
vault write auth/kubernetes/config token_reviewer_jwt="$TOKEN" kubernetes_host="https://kubernetes-cluster:6443" kubernetes_ca_cert="$CRT" issuer="https://kubernetes.default.svc.cluster.local" disable_iss_validation=true

# Create policy
vault policy write kubernetes-vault-injector-policy - <<EOF
path "bucket1/data/directory1/secret1" {
  capabilities = ["read"]
}
EOF

# Create role
vault write auth/kubernetes/role/kubernetes-vault-injector-role bound_service_account_names=vault-injector-serviceaccount bound_service_account_namespaces=namespace1 policies=kubernetes-vault-injector-policy ttl=24h
```

2. Сonfigure kubernetes for vault-injector
```bash
# Create clusterrolebinding with delegator https://developer.hashicorp.com/vault/docs/auth/kubernetes
kubectl create clusterrolebinding vault-client-auth-delegator --clusterrole=system:auth-delegator --group=vault --serviceaccount=namespace1:vault-injector-serviceaccount

# Create secret with serviceaccount token
kubectl apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: vault-k8s-auth-secret
  namespace: namespace1
  annotations:
    kubernetes.io/service-account.name: vault
type: kubernetes.io/service-account-token
EOF
```

3. Example pod annotations for vault-injector
```yaml
annotations:
vault.hashicorp.com/agent-inject: 'true'
vault.hashicorp.com/role: 'kubernetes-vault-injector-role'
vault.hashicorp.com/agent-inject-secret-database-config.txt: 'bucket1/data/directory1/secret1'
```

### Docker engine
#### Run container with sleep
```bash
docker run -d ubuntu:latest sleep infinity
```

#### Clear local artifacts
```bash
docker system prune -a
```

### Ansible
#### Run only role
```bash
ansible -m include_role -a name=role-name inventory-hosts-group
```

#### Install module 
```bash
ansible-galaxy collection install community.docker
```

#### Fix crash on macos with vault module
```bash
export OBJC_DISABLE_INITIALIZE_FORK_SAFETY=YES
```

### Terraform
#### Validate command 
```bash
terragrunt run-all validate
terragrunt hclfmt
```
#### How correctly apply
```bash
terragrunt output
terragrunt plan
terragrunt apply
```
#### Debug mode
```bash
OS_DEBUG=1 TF_LOG=DEBUG terraform apply
```
### Dnscli
#### Show records in zone
```bash
dnscli --token-file ~/.dnscli_token records show '*' --name server1 --zone example.com.
```
#### Create A record in zone
```bash
dnscli --token-file ~/.dnscli_token records create a --name server1 --zone example.com. --a 192.168.0.3
```
#### Create CNAME record in zone
```bash
dnscli --token-file ~/.dnscli_token records create cname --name service1 --zone example.com. --cname server1.example.com.
dnscli --token-file ~/.dnscli_token records create cname --name service2.server2 --zone example.com. --cname service1.server1.example.com.
```
#### Remove A record in zone
dnscli --token-file ~/.dnscli_token records delete a --name service1 --zone example.com. --a 192.168.0.3

### Gitlab
#### Get file by gitlab api
```bash
curl -i -v -L https://gitlab-ci-token:MY_TOKEN@gitlab.example.com/api/v4/projects/21repository/files/Scripts%2Fmy-script%2Esh%5C?ref%5C=main
curl --header "PRIVATE-TOKEN: MY_TOKEN" https://gitlab.example.com/api/v4/projects/21repository/files/Scripts%2Fmy-script%2Esh%5C?ref%5C=main
curl --header "PRIVATE-TOKEN: MY_TOKEN" https://gitlab.example.com/api/v4/projects/1/access_tokens
```
#### Non-interective register runner
```bash
gitlab-runner register --non-interactive --executor docker --docker-image ubuntu:laest --url https://gitlab.example.com/ --registration-token "1234567890" --description "builder-1" --tag-list "docker" --run-untagged="false" --locked="false" --docker-network-mode="gitlab-runner_apps-network" --docker-tlsverify="false" --docker-privileged="true" --docker-oom-kill-disable="false" --docker-disable-cache="false" docker-volumes = ["/var/run/docker.sock:/var/run/docker.sock", "/cache"] --docker-shm-size=0
```
#### Remove package in registry through API 
```bash
curl --request DELETE --header "PRIVATE-TOKEN: token "https://gitlab.example.com/api/v4/projects/1/packages/1"
curl --header "PRIVATE-TOKEN: token" "https://gitlab.example.com/api/v4/projects/1/packages"
```
#### Debug mode for runners
```bash
CI_DEBUG_TRACE: true
```

### Kubernetes
#### Show all host-ports of pods (host-network)
```bash
kubectl get pods -A -o json | jq -r '.items[] | select(.spec.hostNetwork == true) | "\(.metadata.namespace)/\(.metadata.name): \(.spec.containers[].ports // [] | map("\(.containerPort)") | join(", "))"'

``` 
#### Switch context for multiple clusters in single config
```bash
kubectl config use-context kubernetes-admin@kubernetes1
kubectl config use-context kubernetes-admin@kubernetes2
```
#### Update expire certificates 
```bash
# Master nodes
kubeadm certs check-expiration --config kubeadm-config.yaml
kubeadm certs renew all
reboot

# Worker nodes
systemcstl restart kubelet.service
```
#### Delete all matching resources
```bash
kubectl -n default delete deployments $(kubectl -n default get deployments | grep pattern | awk '{print $1}' | tr -s '\r\n' ' ') 
```
#### Get envoy configurations
```bash
kubectl -n gloo-system get cm gateway-proxy-envoy-config -o json | jq '.data."envoy.yaml"' -r
```
#### Setup resources limits
```bash
kubectl set resources deployment deployment1 --limits="cpu=8,memory=6Gi" --requests="cpu=6,memory=4Gi" --containers="container1" --namespace=default
```
#### Create new user
```bash
kubectl config set-credentials o.bervinov \
--client-certificate=/Users/o.bervinov/o.bervinov.crt \
--client-key=/Users/o.bervinov/o.bervinov.key
```
#### Create new job manually
```bash
kubectl -n default create job --from=cronjob/cronjob1 job-$(date +%s)
```
#### Multiple scale deployment
```bash
deployment=(kubectl -n default get deploy | grep -Ev "1/1|2/2" | awk '{print $1}' | grep -v NAME)
for deploy in "${deployment[@]}"; do kubectl -n skellige scale deployment ${deploy} --replicas=2; done
```
#### Gloo enable grpc discover
```bash
kubectl label upstream -n gloo-system upstream1 discovery.solo.io/function_discovery=enabled
kubectl label namespace gloo-system discovery.solo.io/function_discovery=enabled
kubectl label upstream -n gloo-system gloo-system-gloo-9977 discovery.solo.io/function_discovery=disabled
kubectl get upstreams -l discovery.solo.io/function_discovery=enabled
```
#### Debug info with wide
```bash
kubectl -n default get svc -o wide
kubectl -n default get po -o wide
```
#### Added labeles
```bash
# To node
kubectl label nodes node4.example.com storage-class=ssd
# To namespace
kubectl label namespaces default istio-injection=enabled
# To pod
kubectl -n default label pods my_pod istio-proxy=true
```
#### Simple create resources
```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
name: nettools
spec:
containers:
- name: nettools
image: raesene/alpine-nettools
EOF
```
#### Deleted pv in terminating state
```bash
kubectl patch pv pv-name -p '{"metadata":{"finalizers":null}}'
```
#### Run command in container
```bash
kubectl exec -it pod_name -- /bin/bash -c "curl -i -k -L https://metrics-server.kube-system:443"
```
#### Remove hung pods 
```bash
export ns=default
LIST=$(kubectl -n $ns get pods | grep ContainerCreating | awk '{print $1}')
for item in $LIST; do kubectl -n $ns delete pod $item; done
```
#### CNI Calico
##### Getting ippool info
```bash
calicoctl get wep --all-namespaces
calicoctl get ippool
kubectl get ippools
```
##### If ip address no pod is assigned on a specific node
```bash
kubectl get nodes -o jsonpath='{.items[*].spec.podCIDR}
kubectl patch node node5.example.com -p '{"spec":{"PodCIDR":"192.168.0.0/24"}}'
```
##### IPS Address liaked fix
```bash
# https://projectcalico.docs.tigera.io/reference/calicoctl/ipam/check
calicoctl ipam show
calicoctl datastore migrate lock
calicoctl ipam check -o report_leaked.json
calicoctl ipam release --from-report=./report_leaked.json
calicoctl datastore migrate unlock
```
##### Fixed gloo uds discovery (not found upstream)
```bash
kubectl -n kube-monitoring label svc prometheus-operated discovery.solo.io/function_discovery=disabled
```
#### Ceph
```bash
# Cluster status
ceph -s
# Free space on osd
ceph osd df
```
#### Helm
#### Helm push in registry
```bash
curl -u ${HELM_REGISTRY_USER}:${HELM_REGISTRY_PASSWORD} ${HELM_REGISTRY_URL} --upload-file my-helm-chart-1.0.0.tgz -v
```
### Mongodb
#### Sharing grants between dbs
```bash
db.getSiblingDB("admin").grantRolesToUser( "user1", [ { role: "readWrite", db: "mydb" } ] )
```
#### Build RS cluster
```bash
rs.initiate(
    {
       _id: "rs0",
       version: 1,
       members: [
          { _id: 0, host : "10.10.60.2:27017" },
          { _id: 1, host : "10.10.60.3:27017" }
       ]
    }
 )
```
#### Reconfig RS cluster
```bash
rs.reconfig(
{
       _id: "rs0",
       version: 1,
       members: [
          { _id: 0, host : "10.10.60.4:27017" },
          { _id: 1, host : "10.10.60.5:27017" }
       ]
 },
 {
    "force" : true,
    "maxTimeMS" : 120
 }
)
```
#### Create user
```bash
db.createUser(
{	user: "user1",
	pwd: "passwd1",

	roles:[{role: "readWrite" , db:"mydb"}]
}
)
```


### Prometheus
#### Pushgateway push metrics
```bash
echo "test_metric 3.14" | curl --data-binary @- https://prometheus-pushgateway.example.com/metrics/job/test-pushgateway

cat <<EOF | curl --data-binary @- https://prometheus-pushgateway.example.com/metrics/job/test-pushgateway
# TYPE some_metric counter
some_metric{label="val1"} 42
# TYPE another_metric gauge
# HELP another_metric Just an example.
another_metric 2398.283
EOF
```
#### Pushgateway Read metrics
```bash
curl -X GET https://prometheus-pushgateway.example.com/metrics | jq .
```

### SQL
#### Search for duplicates in the Allure Test OPS database
```bash
select * from test_case_example t1 where (select count(*) from test_case_example t2 where t1.parameters = t2.parameters AND t1.test_case_id = t2.test_case_id AND t1.last_status = t2.last_status) > 1 order by parameters;
```
#### Show all indices
```bash
SELECT
    indexname
FROM
    pg_indexes
WHERE
    schemaname = 'public’
ORDER BY
    tablename,
    indexname; 
```
### Others
#### Extend FS (without lvm)
```bash
echo 1 > /sys/block/sdb/device/rescan
sudo xfs_growfs /mnt/data
```
#### Test connection unlimited cycle
```bash
while true; do curl -so L /dev/null https://example.com/somfile.json -w '%{time_total}';echo; done
while true; do curl -so L /dev/null https://example.com/somfile.json  -w "@curl-format.txt"; echo; done
```

#### Check ssl cert by hostname
```bash
openssl s_client -showcerts -connect my-service.example.com:443
```
#### Check udp port connection
nc -uv 11.11.11.12 53

#### Yum install by mask version
yum install containerd*-1.4.13-3.1.el8

#### Fix jagger indexes in elasticsearch after restart (docker container)
```bash
curl -H "Content-Type: application/json" -XPUT localhost:9200/jaeger-*/_settings -d "{ \"index\": { \"number_of_replicas\": 0 }}"
curl -H "Content-Type: application/json" localhost:9200/_cat/health
```
#### Mdadm build soft raid
```bash
sudo mdadm --create --verbose /dev/md3 --level=1 --raid-devices=2 /dev/sdc /dev/sdd
sudo mkfs.ext4 -F /dev/md3
```

# Checking the stability of the connection to the specified resources
```bash
while true; do curl -L -s -o /dev/null -w "%{http_code}" https://google.com/ && echo "\n" && curl -L -s -o /dev/null -w "%{http_code}" https://amazone.com/ && echo "\n" && curl -L -s -o /dev/null -w "%{http_code}" https://www.google.com/ && echo "\n" && curl -L -s -o /dev/null -w "%{http_code}" https://s3.amazone.com/ && echo "\n" && sleep 5; done
```

# Output of statistics on feeds in namespace to csv file
```bash
export NAMESPACE=default
echo "pod_name,container_name,request_cpu,request_memory,limit_cpu,limit_memory" > pod_resources.csv && kubectl -n $NAMESPACE get pods -o json | jq -r '.items[] | .metadata.name as $pod | .spec.containers[] | [$pod, .name, .resources.requests.cpu, .resources.requests.memory, .resources.limits.cpu, .resources.limits.memory] | @csv' >> pod_resources.csv
```

# Checking the current docker hub limits
```bash
curl --head -H "Authorization: Bearer $(curl "https://auth.docker.io/token?service=registry.docker.io&scope=repository:ratelimitpreview/test:pull" | jq -r .token)" https://registry-1.docker.io/v2/ratelimitpreview/test/manifests/latest
```

# Output yaml from configmap in a readable format
kubectl -n <namespace> get cm <configMap> -o jsonpath='{.data.<key>}' | sed 's/\\n/\n/g' | sed 's/\\"/"/g'
