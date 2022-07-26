<p align="center">
    <img src="https://github.com/ondat/trousseau/blob/main/assets/logo-horizontal.png" >
</p>

**_The 5-minute read about Trousseau_**

* [About the name](https://github.com/ondat/trousseau/wiki#about-the-name)
* [What is Trousseau?](https://github.com/ondat/trousseau/wiki#what-is-trousseau)
* [What is Trousseau for?](https://github.com/ondat/trousseau/wiki#what-is-trousseau-for)
* [What does Trousseau solve?](https://github.com/ondat/trousseau/wiki#what-does-trousseau-solve)
* [Production reference](https://github.com/ondat/trousseau/wiki#production-reference)
* [What are Trousseau's design principles?](https://github.com/ondat/trousseau/wiki#what-are-trousseaus-design-principles)
* [How does Trousseau accomplish its goals?](https://github.com/ondat/trousseau/wiki#how-does-trousseau-accomplish-its-goals)

## About the name
The name ***trousseau*** comes from the French language and is usually associated with keys like in ***trousseau de clés*** meaning ***keyring***.

## What is Trousseau?
Trousseau is an open-source project leveraging the [Kubernetes Key Management Service (KMS) provider framework](https://kubernetes.io/docs/tasks/administer-cluster/kms-provider/) to secure Secrets within the Kubernetes *etcd* instance using the concept of Transit Key stored within a remote KMS.  

Trousseau deploys as a DaemonSet and does not require additional skills or toolings as it is native to the Kubernetes Secret API object and the KMS provider plugin framework. 

## What is Trousseau for?
Trousseau is designed to connect the Kubernetes *kube-apiserver* with a remote KMS to encrypt the Secret payload before saving it within the Kubernetes *etcd*. Trousseau is used by customers for test up to production-grade environments.

## What does Trousseau solve?
By using Trousseau, the user will address the following flaws:
* Zero Trust environment
* Kubernetes Secrets are insecure by design as the payload saved in *etcd* is encoded in base64. Anyone having access to kubectl and the related namespace can read the content of the secrets. 
* Third party solutions includes the usage of additional skill and tools slowing down adoption and integration within existing pipeline or GitOps practices.
* Third party solutions are not providing support for native Kubernetes Secret API object usage which is used by low level and critical components of Kubernetes like controllers, CNI, CSI, ...

## Production references
The following blog post provides an overview of a production use case for a Hong Kong based Service Provider leveraging Suse, RKE2, HashiCorp Vault and Trousseau to secure their workload hosted for Government agencies:
* https://www.ondat.io/news/trousseau-open-source-project-made-available-to-add-security-in-kubernetes 

## What are Trousseau's design principles?
- zero trust security model
- develop in Golang
- respectful of Kubernetes native API and the Kubernetes KMS provider plugin framework 
- integrate with multiple KMS provider solutions
- integrate with 3rd party like [SOPS](https://github.com/mozilla/sops)

## How does Trousseau accomplish its goals?
Here is the quote from the [Kubernetes KMS provider page](https://kubernetes.io/docs/tasks/administer-cluster/kms-provider/#before-you-begin) defining the design and architecture principles that Trousseau (referred as KMS plugin) is based on:
> The KMS encryption provider uses an envelope encryption scheme to encrypt data in *etcd*. The data is encrypted using a data encryption key (DEK); a new DEK is generated for each encryption.   
> The DEKs are encrypted with a key encryption key (KEK) that is stored and managed in a remote KMS. The KMS provider uses gRPC to communicate with a specific KMS plugin. The KMS plugin, which is implemented as a gRPC server and deployed on the same host(s) as the Kubernetes master(s), is responsible for all communication with the remote KMS.

![Trousseau workflow](https://github.com/ondat/trousseau/raw/main/assets/Ondat%20Diagram-w-all.png)
