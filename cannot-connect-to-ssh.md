### Error like: "Disconnected: no supported authentication methods available (server sent: publickey)"
```bash
nano /etc/ssh/sshd_config
```
```less
PasswordAuthentication yes 
ChallengeResponseAuthentication yes
```
```bash
/etc/init.d/ssh restart
```