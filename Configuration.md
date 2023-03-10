# Configuration File

Example Config:

```json
{
  "LoggingLevel": "DEBUG",
  "HTTPConfig": {
    "TLSCert": "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----\n",
    "TLSKey": "-----BEGIN RSA PRIVATE KEY-----\n...\n-----END RSA PRIVATE KEY-----\n",
    "AuthPrivateKey": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n",
    "AuthPublicKey": "-----BEGIN PUBLIC KEY-----\n...=\n-----END PUBLIC KEY-----\n",
    "GenerateMissingTLSCert": true,
    "GenerateMissingAuthCert": true,
    "HTTPPort": "80",
    "HTTPSPort": "443",
    "ProxyConfig": {
      "Routes": [
        {
          "Routing": {
            "UseHost": false,
            "Host": "",
            "UsePathPrefix": true,
            "PathPrefix": "/proxy",
            "Timeout": 0,
            "ThrottlePerMinute": 0,
            "SPAMode": false,
            "CORSOrigin": ""
          },
          "Target": "https://google.com"
        },
        {
          "Routing": {
            "UseHost": false,
            "Host": "",
            "UsePathPrefix": true,
            "PathPrefix": "/server",
            "Timeout": 0,
            "ThrottlePerMinute": 0,
            "SPAMode": false,
            "CORSOrigin": ""
          },
          "Target": "http://localhost:3000"
        }
      ]
    },
    "Hostname": "localhost"
  }
}

```

```
{
  // Log level: DEBUG INFO WARNING ERROR

  "LoggingLevel": "INFO",

  "HTTPConfig": {

    // TLS Certificate for HTTPS. If you leave empty, and set GenerateMissingTLSCert to true, cosmos will self-sign a certificate locally (not recommended).

    "GenerateMissingTLSCert": true,
    "TLSCert": "-----BEGIN CERTIFICATE-----\n....\n-----END CERTIFICATE-----\n",
    "TLSKey": "-----BEGIN RSA PRIVATE KEY-----\n...\n-----END RSA PRIVATE KEY-----\n",

    // ed2259 certificate for authentication. If you leave empty, and set GenerateMissingAuthCertto true, cosmos will generate a certificate locally. Unlike HTTPS certificate, this is in fact recommended (unless you want to set the certificate in the env var which is better).

    "GenerateMissingAuthCert": true,
    "AuthPrivateKey": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n",
    "AuthPublicKey": "-----BEGIN PUBLIC KEY-----\n...\n-----END PUBLIC KEY-----\n",

   // server ports and hostname

    "HTTPPort": "80",
    "HTTPSPort": "443",
    "Hostname": "0.0.0.0",

   // settings for proxy

    "ProxyConfig": {
      "Routes": []
    },
  }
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

// whether it is a static folder, and whether it is an SPA (default:false) 

	SPAMode bool

// customize the CORS reply (you shouldn't need to do that, cosmos computes it automatically)

	CORSOrigin string
    }
}
```

# Env Variables


You can overwrite the settings with ENV Variables

```
CONFIG_FILE
LOG_LEVEL
HTTP_PORT
HTTPS_PORT
HOSTNAME
GENERATE_MISSING_TLS_CERT
GENERATE_MISSING_AUTH_CERT
TLS_CERT
TLS_KEY
AUTH_PRIV_KEY
AUTH_PUBLIC_KEY
```