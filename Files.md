To configure which file storage provider is used, modify the ```files.provider``` property. Only one provider can be enabled (unlike authentication providers).

```
files:
  enable: true
  provider: local
  allowedTypes:
    - 'image/jpeg'
    - 'image/png'
    - 'image/gif'
```

## File storage providers

### Local file storage

```
files:
  local:
    dir: uploads
```

### S3 file storage

```
files:
  s3:
    accessKeyId:
    secretAccessKey:
    bucket:
    region:
```
