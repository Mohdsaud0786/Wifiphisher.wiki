git clone git@github.com:FluxionNetwork/fluxion.git

# Or if you prefer https 

git clone https://www.github.com/FluxionNetwork/fluxion.git
cd fluxion 
./fluxion.sh
cd bin/arch
makepkg
pacman -S fluxion

How it works
Scan for a target wireless network.

Launch the Handshake Snooper attack.

Capture a handshake (necessary for password verification).

Launch Captive Portal attack.

Spawns a rogue (fake) AP, imitating the original access point.

Spawns a DNS server, redirecting all requests to the attacker's host running the captive portal.

Spawns a web server, serving the captive portal which prompts users for their WPA/WPA2 key.

Spawns a jammer, deauthenticating all clients from original AP and luring them to the rogue AP.

All authentication attempts at the captive portal are checked against the handshake file captured earlier.

The attack will automatically terminate once a correct key has been submitted.

The key will be logged and clients will be allowed to reconnect to the target access point.

For a guide to the Captive Portal attack, read the Captive Portal attack guide

❗ Requirements
A Linux-based operating system. We recommend Kali Linux 2019.4. An external wifi card is recommended.

Verify commits
Now, every commit should be signed. You can verify the signator using git-verify-commit [commit].![1080](file:///storage/emulated/0/Download/logo%20(1).jpg)