The first time you use Rhine or a program that relies on it, you will get a message that looks something like:
```
15:48:56 proxy.go:107: INFO Generating CA...
15:48:57 proxy.go:112: INFO Copy and register the created 'cert.pem' with your client.
15:48:57 proxy.go:151: INFO proxy server listening on 192.168.0.100:8080
```
You will need to do 2 things on your emulator or phone at this point; install the certificate, and change your proxy settings to use the address displayed on the third line of the example above.

### Cert installation

1. Transfer the `cert.pem` file from the folder you started the proxy from into your emulator, this can differ between emulators but they will generally used a shared folder like this example from LDPlayer:

![](https://i.imgur.com/diYyFTf.jpg)

2. Install the certificate file by going into your emulator's Android settings, for Android 5 you can use the search bar to search for `Install Certificates` or go to Wi-Fi > Advanced (from the drop-down menu) > Install Certificates

![](https://i.imgur.com/8xCHnjk.jpg)

Type in a certificate name and leave the credential use field as the default `VPN and apps`. You may have to create a pattern lock for emulator before being able to install the certificate.

![](https://i.imgur.com/YNU0YnO.jpg)

### Proxy settings

1. Go into the Wi-Fi section of your emulator's Android settings and long press on the connected network, click the `Advanced options` checkbox, change the proxy mode drop-down menu to `Manual` and key in the IP address and port displayed when the program was setting up, `192.168.0.100:8080` in this example.

![](https://i.imgur.com/zs3B7qn.jpg)

2. Restart the emulator and it should show say that the network may be monitored by an unknown third party, which is the expected behavior after installing the certificate earlier. If it doesn't say that in a notification when you start up the emulator, the certificate may not have been installed.

3. If everything goes well, once you reach the home page in the Arknights app, the console should show something similar to:
```
16:06:12 proxy.go:151: INFO proxy server listening on 192.168.0.100:8080
16:06:26 proxy.go:191: INFO User GL_14761010 logged in
16:06:26 dispatch.go:81: INFO Discord RPC loaded.
```