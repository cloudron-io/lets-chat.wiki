To configure which file storage provider is used, modify the ```files.provider``` property. Only one provider can be enabled (unlike authentication providers).

```yml
files:
  enable: true
  provider: local
  maxFileSize: 100000000
  restrictTypes: true
  allowedTypes:
    - 'image/jpeg'
    - 'image/png'
    - 'image/gif'
```

## File storage providers

### Local file storage

```yml
files:
  local:
    dir: uploads
```

### S3 file storage

[See here](https://github.com/sdelements/lets-chat-s3)
