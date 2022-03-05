# Concepts 

## Kubernetes Secrets 

## KMS 

## Zero trust security model
[Trousseau v1.1.0](https://github.com/ondat/trousseau/tree/v1.1.0) introduced the Zero trust security at the heart of the solution by addressing 5 out 6 [key principles]:(https://en.wikipedia.org/wiki/Zero_trust_security_model#Principles_and_Definitions):
- single strong source of user identity with the usage of a KMS (Key Management Services)  
- user authentication with separation of duties (auth for Kubernetes is handled by the DevOps Team and the Security Team for the KMS)
- machine authentication with a Kubernetes ServiceAccount connecting to the KMS
- authorization policies to access an application with a policy linked to the machine authentication and role can be accessed by Trousseau within its namespace
- access control policies within an application with the Trousseau ConfigMap recovering its dedicated settings to access the Transit encryption key

The missing principle is "additional context, such as policy compliance an device health" for which [a GitHub issues](https://github.com/ondat/trousseau/issues/48) has been opened.

# Trousseau 

