# Configuration File

Example Config:

```json
{
  "LoggingLevel": "INFO",
  "MongoDB": "mongodb+srv://admin:123@localhost:2707",
  "HTTPConfig": {
    "TLSCert": "-----BEGIN CERTIFICATE-----\nMIIDVDCCAjy....suLvi4vwSPVvDgitwA==\n-----END CERTIFICATE-----\n",
    "TLSKey": "-----BEGIN RSA PRIVATE KEY-----\nMIIEowIBAAKCAQEArXof.....ueIAaco9gK0zjl\n-----END RSA PRIVATE KEY-----\n",
    "AuthPrivateKey": "-----BEGIN PRIVATE KEY-----.....\n-----END PRIVATE KEY-----\n",
    "AuthPublicKey": "-----BEGIN PUBLIC KEY-----../V8dCG1vn0S4YD4=\n-----END PUBLIC KEY-----\n",
    "GenerateMissingAuthCert": true,
    "HTTPSCertificateMode": "PROVIDED",
    "HTTPPort": "8080",
    "HTTPSPort": "8443",
    "ProxyConfig": {
      "Routes": [
        {
          "Name": "Jellyfin",
          "Description": "Expose Jellyfin to the internet",
          "UseHost": false,
          "Host": "",
          "UsePathPrefix": true,
          "PathPrefix": "/jf",
          "Timeout": 30000,
          "ThrottlePerMinute": 100,
          "CORSOrigin": "",
          "StripPathPrefix": false,
          "AuthEnabled": false,
          "Target": "http://jellyfin:8096",
          "Mode": "SERVAPP"
        }
      ]
    },
    "Hostname": "localhost",
    "SSLEmail": ""
  },
  "DisableUserManagement": false,
  "NewInstall": false
}


```


The settings for the proxy are a list of routes that follow this model:

```
{
    "target": string,
    "Routing": {
// whether you can to redirect to a different host. ex: your host is myserver.com, and you want to proxy photos.myserver.com to your target. Then, set the boolean to true and host to your URL

	UseHost bool
        Host string

// if instead you want to use a path, ex myserver.com/photos

	UsePathPrefix bool
	PathPrefix string

// timeout in ms (default: 10000, or 10 seconds)

	Timeout time.Duration

// max requests per minutes per IP (default: 60)

	ThrottlePerMinute int

// What do you want to serve: SPA, STATIC, PROXY, REDIRECT, SERVAPP (a docker container)

	Mode string

// customize the CORS reply (you shouldn't need to do that, cosmos computes it automatically)

	CORSOrigin string
    }
}
```

# Env Variables


You can overwrite the settings with ENV Variables

```
COSMOS_HTTP_PORT
COSMOS_HTTPS_PORT
COSMOS_HOSTNAME
COSMOS_HTTPS_MODE
COSMOS_GENERATE_MISSING_AUTH_CERT
COSMOS_TLS_CERT
COSMOS_TLS_KEY
COSMOS_AUTH_PRIV_KEY
COSMOS_AUTH_PUBLIC_KEY
COSMOS_LOG_LEVEL
COSMOS_MONGODB
```