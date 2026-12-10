# ACME webhook mijn.host
This is a Cert Manager webhook for [mijn.host](https://mijn.host) DNS.
This webhook is tested with cert-manager: v1.21.3

This is an updated version of [https://github.com/kalverboer/cert-manager-webhook-mijnhost](https://github.com/kalverboer/cert-manager-webhook-mijnhost)
I updated the golang dependencies and added a fix so that the txt records are actually cleaned up by the webhook once the certificate is created.

I made this for my own use and therefor everything in this repository comes with no guarantees or warranty whatsoever.
Feel free to open an issue if you have a question or open a pull request if you want to update something.

## Requirements
* Cert-manager
* mijn.host [API key](https://mijn.host/cp/account/api/#)

## Installation
This webhook can be installed with Helm.

```bash
helm repo add cert-manager-webhook-mijnhost https://ripzura.github.io/cert-manager-webhook-mijnhost/
helm install -n cert-manager cert-manager-webhook-mijnhost/cert-manager-webhook-mijnhost -f values.yaml 
```
A minimal values.yaml looks like this:
```
image:
  repository: ghcr.io/ripzura/cert-manager-webhook-mijnhost
  tag: 0.2.1
  pullPolicy: IfNotPresent
```

## Issuer

1. Encode the mijn.host API key in Base64 and create a secret.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mijnhost-api-key
  namespace: cert-manager
type: Opaque
data:
  applicationSecret: APIKEY_BASE64
```

2. Create issuer
I used a ClusterIssuer in this example

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: mijnhost-issuer
spec:
  acme:
    email: jouw@email.com
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: mijnhost-issuer-key
    solvers:
    - dns01:
        webhook:
          groupName: acme.mijnhost
          solverName: mijnhost
          config:
            applicationSecretRef:
              name: mijnhost-api-key
              key: applicationSecret
```

3. Create certificate

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: example-com
spec:
  secretName: example-com-tls
  issuerRef:
    name: mijnhost-issuer
    kind: ClusterIssuer
  dnsNames:
  - "example.com"
  - "testz0r.example.com"
```

# Running the test suite

All DNS providers **must** run the DNS01 provider conformance testing suite,
else they will have undetermined behaviour when used with cert-manager.

**It is essential that you configure and run the test suite when creating a
DNS01 webhook.**

You can run the test suite with:

```bash
$ TEST_ZONE_NAME=example.com. make test
```

