Twilio's Java SDK auto-configures based on two environment variables: `TWILIO_ACCOUNT_SID` and `TWILIO_AUTH_TOKEN`. SMS is also disabled by default, and can be enabled in application.yml:

```
twilio:
  enabled: true
  from-number: +13214560987
```

These can also be set by environment variable if desired.