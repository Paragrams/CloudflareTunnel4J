# CloudflareTunnel4J
An unffocial Cloudflare tunnel library for Java

# WARNING
This library is not an official product developed in collaboration with Cloudflare. It was created to facilitate the use of named tunnel services in Java, eliminating the need for a manual Cloudflare installation.

# How To Operate?
• Create a CloudflareTunnel object.
• Configure the credentials. 
• Start the tunnel with try block. 

# All Methods
• create() -> declaration CloudflareTunnel object.
• setToken(String text) -> configuration the primary credentials for a named tunnel. 
• start() -> starting the tunnel process with ProcessBuilder.
• getLog() -> contains logs from the tunnel.
• stop() -> close and stop the tunnel. 

# Example
``` CloudflareTunnel tunnel = CloudflareTunnel.create().setToken(YOUR_TOKEN).start(); ```
