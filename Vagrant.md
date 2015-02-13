Make sure you have a recent version of [Vagrant](https://www.vagrantup.com/) installed.

```
git clone https://github.com/sdelements/lets-chat.git
cd lets-chat
vagrant up
```

Access the app at: [http://localhost:5000](http://localhost:5000)

#### Important Security Notes

See https://github.com/sdelements/lets-chat/wiki/Authentication#local-authentication for details on changing the default authentication settings. The default settings are likely too insecure for your environment.

###  XMPP

An XMPP server is setup at the following location:

 * Server: localhost
 * Port: 5222
