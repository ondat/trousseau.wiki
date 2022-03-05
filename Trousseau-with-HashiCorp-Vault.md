## Overview
Trousseau installation deploys and maintains its component as container using native Kubernetes API and mechanism along with the standard KMS (Key Management Service) tooling.   

In production-grade environment, a *separation of duties* will most likely be in place dividing the work between a DevOps team in charge of the Kubernetes side while a Security team will be in charge of the KMS one. The installation guide will mention who is doing what with ***DevOps team*** and ***Security team*** mark. 

The following workflow shows the installation steps and owners:

| # | Activity |Responsible Team|
|-------|----------|----------------|
| 1 | [Create a Kubernetes ServicesAccount](https://github.com/ondat/trousseau/wiki/Trousseau-with-HashiCorp-Vault#create-a-kubernetes-serviceaccount-devops-team) | ***DevOps***|
| 2 | [HashiCorp Vault Kubernetes Authentication & Transit engine](https://github.com/ondat/trousseau/wiki/Trousseau-with-HashiCorp-Vault#hashicorp-vault-kubernetes-authentication--transit-engine-devops--security-team) | ***DevOps*** & ***Security***|
| 3 | [Create a Trousseau Kubernetes ConfigMap](https://github.com/ondat/trousseau/wiki/Trousseau-with-HashiCorp-Vault#create-a-trousseau-kubernetes-configmap-devops-team) | ***DevOps***|
| 4 | [Deploy the Trousseau DaemonSet](https://github.com/ondat/trousseau/wiki/Trousseau-with-HashiCorp-Vault#deploy-trousseau-daemonset-devops-team) | ***DevOps***|
| 5 | [Enable Trousseau KMS provider in ```kube-apiserver```](https://github.com/ondat/trousseau/wiki/Trousseau-with-HashiCorp-Vault#enable-trousseau-kms-provider-in-kube-apiserver-devops)| ***DevOps***|
| 6 | Replace existing Kubernetes secrets with encrypted ones using Trousseau | ***DevOps***|

## Requirements (DevOps & Security Teams)

### Generic
- an internet access or follow the disconnected requirements
- ```kubectl``` CLI on an bastion host with access to Kubernetes
- ```vault``` CLI an bastion host with access to the HashiCorp Vault instance

### Test environment
- a working Kubernetes cluster with 1 control plane node & 1 worker node
- a dev/test HashiCorp Vault Community
  - deployed within a Kubernetes (not the same one as Trousseau to avoid a dependency circle of death) 
  - outside of Kubernetes as a virtual machine or a [cloud instances](https://cloud.hashicorp.com/)

### Production environment
- a working Kubernetes cluster with 3 control plane nodes & 1 worker node
- a production-grade HashiCorp Vault Enterprise deployment 

## Disconnected requirements (DevOps Team)
Performing a disconnected deployment, the container image will need to be mirrored within the organization container registry. Here is an example using a Google Cloud Platform private container registry:

```
docker pull ghcr.io/ondat/trousseau:v1.1.0
docker pull vault:1.9.4
docker tag ghcr.io/ondat/trousseau:v1.1.0 us-central1-docker.pkg.dev/shaped-complex-318513/ondat/trousseau:v1.1.0
docker tag vault:1.9.4 us-central1-docker.pkg.dev/shaped-complex-318513/vault/vault:1.9.4
docker push us-central1-docker.pkg.dev/shaped-complex-318513/ondat/trousseau:v1.1.0
docker push us-central1-docker.pkg.dev/shaped-complex-318513/vault/vault:1.9.4
```

During the installation steps, a DaemonSet will be used to deploy Trousseau on Kubernetes. Along with other paramters, the DaemonSet defines what container images are required and where to get them via the paramters ```image:```. 

Based on the above push of the images within a local container image registry, edit the followings in the DaemonSet to target local container image registry:

Original for connect installation:
```YAML
      initContainers:
        - name: vault-agent
          image: vault
```

```YAML
      containers:
        - name: vault-kms-provider
          image: ghcr.io/ondat/trousseau:v1.1.0
```

Modified for disconnected installation:
```YAML
      initContainers:
        - name: vault-agent
          image: us-central1-docker.pkg.dev/shaped-complex-318513/vault/vault:1.9.4
```

```YAML
      containers:
        - name: vault-kms-provider
          image: us-central1-docker.pkg.dev/shaped-complex-318513/ondat/trousseau:v1.1.0
```

## HashiCorp Vault dev/test (DevOps Team)
This step provide the DevOps team with a dev/test HashiCorp Vault Community to validate the end-to-end native and secure Kubernetes Secret management with Trousseau. 

Note: skip this step if the target is a production-grade environment and contact the Security Team. 

* Start a Vault instance on the VM using ```screen```
```
screen
vault server -dev -dev-listen-address 0.0.0.0:8200
``` 

* Output of the console from starting HashiCorp Vault
```
2022-03-05T10:35:10.760Z [INFO]  core.cluster-listener.tcp: starting listener: listener_address=0.0.0.0:8201
2022-03-05T10:35:10.760Z [INFO]  core.cluster-listener: serving cluster requests: cluster_listen_address=[::]:8201
2022-03-05T10:35:10.760Z [INFO]  core: post-unseal setup starting
2022-03-05T10:35:10.761Z [INFO]  core: loaded wrapping token key
2022-03-05T10:35:10.761Z [INFO]  core: successfully setup plugin catalog: plugin-directory="\"\""
2022-03-05T10:35:10.762Z [INFO]  core: successfully mounted backend: type=system path=sys/
2022-03-05T10:35:10.762Z [INFO]  core: successfully mounted backend: type=identity path=identity/
2022-03-05T10:35:10.762Z [INFO]  core: successfully mounted backend: type=cubbyhole path=cubbyhole/
2022-03-05T10:35:10.765Z [INFO]  core: successfully enabled credential backend: type=token path=token/
2022-03-05T10:35:10.765Z [INFO]  rollback: starting rollback manager
2022-03-05T10:35:10.765Z [INFO]  core: restoring leases
2022-03-05T10:35:10.765Z [INFO]  expiration: lease restore complete
2022-03-05T10:35:10.765Z [INFO]  identity: entities restored
2022-03-05T10:35:10.765Z [INFO]  identity: groups restored
2022-03-05T10:35:10.766Z [INFO]  core: post-unseal setup complete
2022-03-05T10:35:10.766Z [INFO]  core: vault is unsealed
2022-03-05T10:35:10.769Z [INFO]  core: successful mount: namespace="\"\"" path=secret/ type=kv
2022-03-05T10:35:10.779Z [INFO]  secrets.kv.kv_42530b65: collecting keys to upgrade
2022-03-05T10:35:10.779Z [INFO]  secrets.kv.kv_42530b65: done collecting keys: num_keys=1
2022-03-05T10:35:10.779Z [INFO]  secrets.kv.kv_42530b65: upgrading keys finished
WARNING! dev mode is enabled! In this mode, Vault runs entirely in-memory
and starts unsealed with a single unseal key. The root token is already
authenticated to the CLI, so you can immediately begin using Vault.

You may need to set the following environment variable:

    $ export VAULT_ADDR='http://0.0.0.0:8200'

The unseal key and root token are displayed below in case you want to
seal/unseal the Vault or re-authenticate.

Unseal Key: 2c8NWfkyJg+J5Xg8xauuqlFVIM9XVI/R+/IG/YaBcEs=
Root Token: s.4IAk5slZxawzJFBcKhzWM2eP

Development mode should NOT be used in production installations!
```

* Verify the access from the admin host 
```
export VAULT_ADDR=http://tdevhvc-01.trousseau.io:8200
export VAULT_TOKEN=s.4IAk5slZxawzJFBcKhzWM2eP
vault status 
```

* Output of the console:
```
Key             Value
---             -----
Seal Type       shamir
Initialized     true
Sealed          false
Total Shares    1
Threshold       1
Version         1.9.3
Storage Type    inmem
Cluster Name    vault-cluster-caa9ea4c
Cluster ID      701cb42f-adfc-52aa-2a5a-53776fed0138
HA Enabled      false
```


## Deploying Trousseau

This guide assumes the API Vault endpoint is ```tdevhvc-01.trousseau.io``` using the [HashiCorp Vault dev/test deployment](https://github.com/ondat/trousseau/wiki/Trousseau-with-HashiCorp-Vault#hashicorp-vault-devtest).

### Create a Kubernetes ServiceAccount (DevOps Team)

* Create ServiceAccount
```
kubectl -n kube-system create serviceaccount vault-auth
```

* Create the ServiceAccount config file ```vault-auth-serviceaccount.yaml```
```YAML
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
   name: role-tokenreview-binding
   namespace: kube-system
roleRef:
   apiGroup: rbac.authorization.k8s.io
   kind: ClusterRole
   name: system:auth-delegator
subjects:
- kind: ServiceAccount
  name: vault-auth
  namespace: kube-system
``` 

* Apply the ServiceAccount config file ```vault-auth-serviceaccount.yaml```
```
kubectl apply -f vault-auth-serviceaccount.yaml
```

### HashiCorp Vault Kubernetes Authentication & Transit engine (DevOps & Security team)

* Enable and configure a Transit engine (Security team)
```
vault secrets enable transit
vault write -f transit/keys/trousseau-kms-vault
```

* Enable HashiCorp Vault policy to access a key-value store for Trousseau (Security team)
```
vault policy write trousseau-kv-ro - <<EOF
path "secret/data/trousseau/*" {
    capabilities = ["read", "list"]
}
EOF
```

* Inject Trousseau configuration parameters within HashiCorp Vault key-value store (Security team)
```
vault kv put /secret/trousseau/config transitkeyname=trousseau-kms-vault \
vaultaddress=$VAULT_ADDR vaulttoken=$VAULT_TOKEN \
 ttl=30s
```

***Note: the $VAULT_TOKEN in this example will be the root token as per the [HashiCorp Vault dev/test deployment](https://github.com/ondat/trousseau/wiki/Trousseau-with-HashiCorp-Vault#hashicorp-vault-devtest). In production-grade environment a dedicated Vault token for Trousseau should be created and used in the above configuration.*** 

* Configure Kubernetes Auth method in HashiCorp Vault (DevOps & Security team)
```
export VAULT_SA_NAME=$(kubectl -n kube-system get sa vault-auth \
    --output jsonpath="{.secrets[*]['name']}")
```
```
export SA_JWT_TOKEN=$(kubectl -n kube-system get secret $VAULT_SA_NAME \
    --output 'go-template={{ .data.token }}' | base64 --decode)
```
```
export SA_CA_CRT=$(kubectl -n kube-system config view --raw --minify --flatten \
    --output 'jsonpath={.clusters[].cluster.certificate-authority-data}' | base64 --decode)
```
```
export K8S_HOST=$(kubectl config view --raw --minify --flatten \
    --output 'jsonpath={.clusters[].cluster.server}')
```
**NOTE**: the ```K8S_HOST``` might return ```https://127.0.0.1:6443``` resulting to a failure when Vault will dialback to the Kubernetes cluster to do an API call for the ```tokenreviews```.   
Export manually the external IP/FQDN (like ```export K8S_HOST=https://tdevk8s-01.trousseau.io:6443``` giving access to your clusters API server from an external resource (like the Vault server). 

```
vault auth enable kubernetes
vault write auth/kubernetes/config \
        token_reviewer_jwt="$SA_JWT_TOKEN" \
        kubernetes_host="$K8S_HOST" \
        kubernetes_ca_cert="$SA_CA_CRT" \
        issuer="https://kubernetes.default.svc.cluster.local"
vault write auth/kubernetes/role/trousseau \
        bound_service_account_names=vault-auth \
        bound_service_account_namespaces=kube-system \
        policies=trousseau-kv-ro \
        ttl=24h
```

### Create a Trousseau Kubernetes ConfigMap (DevOps Team)

* Create Trousseau's ConfigMap file ```vault-configmap.yaml```
```YAML
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: trousseau-vault-agent-config
  namespace: kube-system
data:
  vault-agent-config.hcl: |
    exit_after_auth = true
    pid_file = "/home/vault/pidfile"
    auto_auth {
        method "kubernetes" {
            mount_path = "auth/kubernetes"
            config = {
                role = "trousseau"
            }
        }
        sink "file" {
            config = {
                path = "/home/vault/.vault-token"
            }
        }
    }

    template {
    destination = "/etc/secrets/config.yaml"
    contents = <<EOT
    {{- with secret "secret/data/trousseau/config" }}
    --- 
    provider: vault
    vault:
      keynames:
      - {{ .Data.data.transitkeyname }} 
      address: {{ .Data.data.vaultaddress }} 
      token: {{ .Data.data.vaulttoken }} 
    {{ end }} 
    EOT
    }
```

* Apply Trousseau's ConfigMap file ```vault-configmap.yaml```
```
kubectl apply -f vault-configmap.yaml
```

### Deploy Trousseau DaemonSet (DevOps Team)

* Deploy Trousseau custom DaemonSet (except for [RKE2](https://github.com/ondat/trousseau/wiki/Connected-installation#rke2))
trousseau-daemonset.yaml:
```YAML
---
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: vault-kms-provider
  namespace: kube-system
  labels:
    tier: control-plane
    app: vault-kms-provider
spec:
  selector:
    matchLabels:
      name: vault-kms-provider
  template:
    metadata:
      labels:
        name: vault-kms-provider
    spec:
      serviceAccountName: vault-auth
      priorityClassName: system-cluster-critical
      hostNetwork: true
      initContainers:
        - name: vault-agent
          image: vault
          securityContext:
            privileged: true
          args:
            - agent
            - -config=/etc/vault/vault-agent-config.hcl
            - -log-level=debug
          env:
            - name: VAULT_ADDR
              value: http://tdevhvc-01.trousseau.io:8200
          volumeMounts:
            - name: config
              mountPath: /etc/vault
            - name: shared-data 
              mountPath: /etc/secrets
      containers:
        - name: vault-kms-provider
          image: ghcr.io/ondat/trousseau:v1.1.0
          imagePullPolicy: Always
          env:                        
            #- name: VAULT_NAMESPACE    # For Enterprise - set the value for the namespace
            #  value: admin
            - name: VAULT_SKIP_VERIFY # For vault deployment with a self-signed certificate
              value: "true"           
          args:
            - -v=5
            - --config-file-path=/opt/trousseau/config.yaml
            - --listen-addr=unix:///opt/vault-kms/vaultkms.socket                            # [REQUIRED] Version of the key to use
            - --log-format-json=false
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop:
              - ALL
            readOnlyRootFilesystem: true
            runAsUser: 0
          ports:
            - containerPort: 8787
              protocol: TCP
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8787
            failureThreshold: 3
            periodSeconds: 10
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 300m
              memory: 256Mi
          volumeMounts:
            - name: vault-kms
              mountPath: /opt/vault-kms
            - name: shared-data
              mountPath: /opt/trousseau/
      volumes:
        - name: vault-kms
          hostPath:
            path: /opt/vault-kms
        - configMap:
            items:
              - key: vault-agent-config.hcl
                path: vault-agent-config.hcl
            name: trousseau-vault-agent-config
          name: config
        - emptyDir: {}
          name: shared-data
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: node-role.kubernetes.io/control-plane
                    operator: Exists
      tolerations:
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule
        - key: node-role.kubernetes.io/etcd
          operator: Exists
          effect: NoExecute
```

* Verify the Trousseau's deployment status
```
kubectl get pod -n kube-system
```

### Enable Trousseau KMS provider in kube-apiserver (DevOps Team)
This part is specific to the Kubernetes distribution being used. 


### Generic 

* Create the KMS provider plugin EncryptionConfiguration file
```
---
kind: EncryptionConfiguration
apiVersion: apiserver.config.k8s.io/v1
resources:
  - resources:
      - secrets
    providers:
      - kms:
          name: vaultprovider
          endpoint: unix:///opt/vault-kms/vaultkms.socket
          cachesize: 1000
      - identity: {} 
```

* Reconfigure the ```kube-apiserver``` to target the ```EncryptionConfiguration``` file 
* Restart the ```kube-apiserver```

### RKE2

* Create a RKE2 config file within ```/etc/rancher/rke2/config.yaml```
```
---
kube-apiserver-arg:
  - "--encryption-provider-config=/var/lib/rancher/rke2/server/cred/vault-kms-encryption-config.yaml" 
kube-apiserver-extra-mount:
  - "/opt/vault-kms:/opt/vault-kms"
tls-san:
  - tdevk8s-01.trousseau.io
```
* Enable ```kube-apiserver``` to hand over secret payloads towards Trousseau by copy the DaemonSet ```trousseau-daemonset.yaml``` in the ```/var/lib/rancher/rke2/server/manifests/``` so RKE2 can pick it up automatically 
* Create the EncryptionConfiguration within ```/var/lib/rancher/rke2/server/cred/vault-kms-encryption-config.yaml``` to refer the KMS provider to the ```kube-apiserver```
* Restart ```kube-apiserver```
```
systemctl restart rke2-server
```

