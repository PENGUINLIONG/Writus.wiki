# Configure Writus

Writus is a highly configurable Blog generator. It allows you to control it's most behavior.

## Configuration File

Writus currently expose these values as configurable:

|Key|Default Value|Description|
|-|-|-|
|`"host_addr"`|`127.0.0.1`|Address of the host machine.|
|`"port"`|`8080`|Port to listen on host machine. It's commonly not recommended to directly use port `80` because it requires you to start up Writus with privilege, i.e., you have to `sudo writus`.|
|`"tls"`|-|See TLS Configuration below|
|`"extra"`|-|See Extra Configuration below|
|`"static_files"`|-|See static file mapping below|

Default values will be inserted if there is something not included in the config file.

## TLS Configuration

TLS configuration is the tls part of `Writus.toml`. It's hightly recommended to run Writus with TLS so that you can execute previleged operations securely with APIs. If you don't have a certificate, [Let's Encrypt!](https://letsencrypt.org/)

There are two fields needed in table `[tls]`:

|Key|Description|
|-|-|
|`"cert_path"`|Path to certificate `.pem` file.|
|`"key_path"`|Path to private key `.pem` file.|

If you are using Let's Encrypt and their Certbot, run `certbot certificates` to see where the certificate and the private key are.

**NOTE** Certbot will produce a key not directly usable to Writus (because it's not RSA key). But the private key can be converted to an valid RSA one with OpenSSL:

```sh
openssl rsa -inform PEM -outform PEM -in privkey.pem -out privkey.rsa.pem
```

It's well-known that OpenSSL is vulnerable to types of attack，so Writus uses a rusty alternative, [rustls](https://github.com/ctz/rustls), to support TLS. If it really does matter, you still want to use OpenSSL, you can run Writus without TLS configuration, and use Nginx to proxy your HTTPS requests to Writus.

## Extra Configuration

Extra information is needed to start up Writus APIs (and views). For Writus v1, you will need:

|Key|Default Value|Description|
|-|-|-|
|`"published_dir"`|`./published`|The directory where articles and resources are placed.|
|`"auth_token"`|-|The token used to check whether you have the privilege to modify resources. To show your authority, `Authority` header with `Bearer` is needed in HTTP request headers|
|`index_key`|`"published"`|The metadata key used indexing articles. It's the only evidence used to sort indexed articles.|
|`index_key_type`|`"datetime"`|The type of index key. One of `datetime`, `string`, or `integer`.|
|`entries_per_request`|`5`|The number of entries per request.|
|`allowed_exts`|Table|A mapping extension names to MIME. Extensions must not be prefixed by `.` or `*.`.|
|`template_dir`|`"./templates"`|The directory to find templates.|

## Static File Mapping

Writus allows you to map a certain absolute path to a local file. In `[static_files]`, absolute HTTP URL paths (paths prefixed by `/`) are mapped to local file paths. For example, mapping `/control/new-post` to `F:/blog/new_post.html`, `"/control/new-post" = "F:/blog/new_post.html"` is in the table. The mapped files are read when Writus starts up; if the file is absent or is not accessible, Writus will panic. No matter what content of the local file is, the response is always headed by `Content-Type` with `text/html; charset=UTF-8`.

During routing, mappings are checked in prior to APIs. You can use this characteristic to disable APIs you don't want to expose.
