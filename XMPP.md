Enable XMPP-Multi User Chat (MUC) with the following settings:

```yml
xmpp:
  enable: true
  roomCreation: false
  debug:
    handled: false
    unhandled: false
  port: 5222
  host: localhost
  tls:
    enable: true
    key: ./server.key
    cert: ./server.crt
```

#### Connection Details

* Users connect to `xmpp.port` and authenticate with *username*@`xmpp.host`

* Users retrieve the room list from conference host:

  - conference.`xmpp.host`

#### Secure Messaging (TLS Support)

Protect your XMPP communication by providing the following values for `tls`:

- `tls.key` path to the private key of the server in PEM format.
- `tls.cert` path to the server certificate in PEM format.

#### Debugging

To help you debug XMPP set `xmpp.debug` settings:

- `xmpp.debug.handled` outputs to the console the XMPP traffic that is currently supported
- `xmpp.debug.unhandled` outputs to the console the XMPP traffic which is not yet supported

#### Creating rooms via XMPP

Enable the `xmpp.roomCreation` setting to allow users to create rooms via XMPP.

#### Supported Clients

##### Desktop
- [Adium](https://adium.im/)
- [Pidgin](https://www.pidgin.im/)
- [Profanity](http://profanity.im/)
- [Psi](http://psi-im.org/)

##### Android
- [Xabber](https://play.google.com/store/apps/details?id=com.xabber.android)
- [Talkonaut](https://play.google.com/store/apps/details?id=com.talkonaut.android)

##### Blackberry
- [IM+](https://appworld.blackberry.com/webstore/content/6911/)

#### Connection Issues

1. If you can connect to XMPP, but you can't login - make sure you have configured the XMPP host setting, this is a must.