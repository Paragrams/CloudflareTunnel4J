# CloudflareTunnel4J

An unofficial Cloudflare Tunnel library for Java.

> [!WARNING]
> This library is not an official Cloudflare product, nor was it developed in collaboration with Cloudflare. It was created to make named tunnels easy to use in Java without installing Cloudflare manually.

## Usage

1. Create a `CloudflareTunnel` object.
2. Configure the credentials.
3. Start the tunnel inside a `try` block.

## Methods

| Method | Description |
| --- | --- |
| `create()` | Creates a `CloudflareTunnel` object. |
| `setToken(String token)` | Sets the token for a credentials configuration. |
| `setUrl(String url)` | Sets the origin URL to expose (localhost or any reachable host), e.g. `http://192.168.1.10:8080`. |
| `start()` | Starts the tunnel process using `ProcessBuilder`. |
| `getLog()` | Returns the tunnel logs. |
| `stop()` | Stops and closes the tunnel. |

## Example

```java
try {
    CloudflareTunnel tunnel = CloudflareTunnel.create()
            .setToken("YOUR_TOKEN")
            .setUrl("URL")
            .start();

    // Call tunnel.stop() when you're done
} catch (Exception e) {
    e.printStackTrace();
}
```
