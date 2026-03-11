# Istio JWT Demo Helm Chart

This Helm chart deploys a secure, production-grade Istio lab environment including HTTPS/TLS gateway access, GCP JWT authentication, and STRICT mutual TLS (mTLS).

## 🚀 Features

- **End-to-End Encryption**: HTTPS on port 443 via Istio Ingress Gateway.
- **Automated TLS**: `cert-manager` integration for automatic certificate issuance.
- **Identity-Based Auth**: GCP Identity Token validation using Istio `RequestAuthentication`.
- **Zero-Trust Enforcement**: `AuthorizationPolicy` restricted to a specific GCP Service Account.
- **Mesh Security**: `STRICT` mTLS for all pod-to-pod communication.

## 📋 Prerequisites

Before installing the chart, ensure you have:

1.  **Kubernetes Cluster**: e.g., Minikube.
2.  **Istio Installed**: `istioctl install --set profile=demo -y`.
3.  **Cert-Manager Installed**: 
    ```bash
    kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.3/cert-manager.yaml
    ```
4.  **Local Host Entry**: Map `mesh-lab.local` to your cluster IP (127.0.0.1 for Minikube tunnel) in `/etc/hosts` or `C:\Windows\System32\drivers\etc\hosts`.
5.  **Minikube Tunnel**: Running in a separate terminal with Administrator privileges.

## 🛠️ Installation

```bash
# From the chart directory
helm install istio-jwt ./istio-jwt-demo
```

## ⚙️ Configuration

The following table lists the configurable parameters of the chart and their default values.

| Parameter | Description | Default |
|---|---|---|
| `namespace` | Namespace for the lab resources | `mesh-lab` |
| `hostname` | The domain name for the gateway | `mesh-lab.local` |
| `serviceAccountEmail1` | GCP Service Account allowed to access /app1 | `gh-wif-test@...` |
| `serviceAccountEmail2` | GCP Service Account allowed to access /app2 | `` |
| `jwt.issuer` | The JWT issuer URL | `https://accounts.google.com` |
| `jwt.jwksUri` | The JWKS keys endpoint | `https://www.googleapis.com/oauth2/v3/certs` |
| `security.mtlsMode` | mTLS enforcement mode | `STRICT` |

To override values during installation:
```bash
helm install istio-jwt ./istio-jwt-demo --set serviceAccountEmail="your-sa@project.id.com"
```

## ✅ Verification

### 1. Generate a GCP Identity Token
```bash
TOKEN=$(gcloud auth print-identity-token --include-email --impersonate-service-account=YOUR_SA_EMAIL)
```

### 2. Verify Secure Access
```bash
# Happy Path - 200 OK
curl -k -H "Authorization: Bearer $TOKEN" https://mesh-lab.local:443

# No Token - 403 Forbidden
curl -k https://mesh-lab.local:443

# Bad Token - 401 Unauthorized
curl -k -H "Authorization: Bearer invalid-token" https://mesh-lab.local:443
```

## 🧹 Cleanup

```bash
helm uninstall istio-jwt
```
