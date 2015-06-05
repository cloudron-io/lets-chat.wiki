Direct 1-to-1 chats are currently only available to XMPP users. Both users in the conversation need to be logged in via XMPP.

Add the following to your settings.yml file to enable:

```yml
private:
  enable: true
  roster: online # online / all
  expire: 360 # false or number of minutes
```