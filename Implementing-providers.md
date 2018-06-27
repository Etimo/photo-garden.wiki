# Implementing providers

This page is a collection of the functionality needed when implementing a provider:

Keep the url paths consistent between providers.

Auth/Login:
- [ ] Login (GET <provider>/auth/start) - Initiate an authorization flow
- [ ] Auth callback (GET <provider>/auth/finish) - Finish an authorization flow
  - [ ] Handle successful auth
  - [ ] Handle declined auth
  - [ ] Handle other error

Subscription (push):
- [ ] Enable subscription of data (webhooks) (POST <provider>/subscription)
- [ ] Disable subscription of data (webhooks) (DELETE <provider>/subscription)
- [ ] Webhook data endpoint (POST <provider>/subscription/data)

## Existing providers

The following providers are implemented in some ways.

### Google Drive (google-drive)

- [X] Login
- [X] Auth callback
  - [ ] Handle successful auth
  - [ ] Handle declined auth
  - [ ] Handle other error
- [ ] Enable subscription
- [ ] Disable subscription
- [ ] Webhook data

### Dropbox (dropbox)

- [X] Login
- [X] Auth callback
  - [ ] Handle successful auth
  - [ ] Handle declined auth
  - [ ] Handle other error
- [ ] Enable subscription
- [ ] Disable subscription
- [ ] Webhook data

### Instagram (instagram)

- [X] Login
- [X] Auth callback
  - [ ] Handle successful auth
  - [ ] Handle declined auth
  - [ ] Handle other error
- [ ] Enable subscription
- [ ] Disable subscription
- [ ] Webhook data

## Future providers

* OneDrive
* iCloud
* Box
* 
