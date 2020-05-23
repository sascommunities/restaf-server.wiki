# TLS Support

restaf-server can be configured to support TLS.

This is accomplished by the following configurations

## APPHOST

Use https when specifying the APPHOST and APPORT as shown below.

```ini
APPHOST=https://mymachine
APPPORT=443
```

## Cerficates

You must specify one of the following sets

### Set 1: Certificate and key

```ini
TLS_KEY=path-to-key
TLS_CERT=path-to-cert
```

### Set 2: Specify in pfx format

```ini
TLS_PFX=../certs/sascert/sascert2.pfx
TLS_PW=rafdemo
```

### CA Bundle

Optionally you can also pass in a CA bundle

```ini
TLS_CABUNDLE=path-to-your-ca-bundle
```
