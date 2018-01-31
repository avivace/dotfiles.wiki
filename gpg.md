

```
gpg --list-keys
gpg --full-generate-key
```

### Import Keys

Both for private and public key

```
gpg --import $FILE
```

### Trust

```
gpg --edit-key $FINGERPRINT
gpg> trust
``` 