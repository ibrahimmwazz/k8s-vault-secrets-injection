# Zero-Trust Secrets Management (Kubernetes & Vault)

This repository showcases an elite DevSecOps architectural pattern: **Zero-Trust Dynamic Secrets Injection**. Using HashiCorp Vault alongside Kubernetes, this project demonstrates how to completely eliminate hardcoded credentials and long-lived secrets from application source code.

## 🛡️ The Problem (Secrets Sprawl)
Developers historically stored database passwords, API keys, and cloud credentials in `.env` files, config maps, or even directly in source code. If an attacker breaches the repository or the server, the keys to the kingdom are immediately exposed. Furthermore, these static secrets are rarely rotated.

## 🏗️ The DevSecOps Solution (Vault Mutating Webhook)
This architecture utilizes **HashiCorp Vault Agent Injector** to securely deliver dynamic, short-lived credentials directly into Kubernetes Pods at runtime.

### How it works:
1. **Dynamic Credentials**: Vault is configured with a Database Engine. When an application requests access, Vault generates a brand-new database user and password on the fly, valid only for a short Time-To-Live (TTL).
2. **Kubernetes Native Authentication**: The application authenticates to Vault automatically using its Kubernetes Service Account Token (Identity).
3. **Agent Injection (Sidecar)**: The `k8s/web-app-deployment.yaml` uses specific Vault annotations. When Kubernetes attempts to spin up the Pod, the Vault Mutating Admission Webhook intercepts the request and injects a hidden sidecar container.
4. **In-Memory Delivery**: The sidecar retrieves the dynamic credentials from Vault and writes them to a shared, in-memory `tmpfs` volume (`/vault/secrets/`). 
5. **Security Guarantee**: The secrets exist only in RAM, are never written to disk, never stored in Git, and expire automatically.

## 📁 Repository Structure
- `k8s/vault-agent-config.yaml`: The configuration dictating how the Vault sidecar authenticates and renders secrets using Consul Template logic.
- `k8s/web-app-deployment.yaml`: The deployment manifest containing the Vault annotations that trigger the secret injection.

## 🚀 How to Deploy
*(Prerequisite: A Kubernetes cluster with HashiCorp Vault installed via Helm)*

1. Enable Kubernetes auth and the Database Secrets Engine in Vault.
2. Apply the deployment:
   ```bash
   kubectl apply -f k8s/vault-agent-config.yaml
   kubectl apply -f k8s/web-app-deployment.yaml
   ```
3. Check the logs of the application pod to see that it successfully loaded the dynamically generated Vault credentials!

## 📝 Author
Demonstration of advanced Zero-Trust Secrets Management for DevSecOps portfolios.
