This page is all about the existing `Sekrat::Crypter` implementations that we know about.

## Passthrough ##

`Sekrat::Crypter::Passthrough` is a no-op Crypter that is provided in the base Sekrat gem. It doesn't actually do any encryption at all, and it's the default Crypter used unless you specify something different when calling `Sekrat.manager`.

### Usage ###

```ruby
require 'sekrat'
require 'sekrat/crypter/passthrough'

confidant = Sekrat.manager(crypter: Sekrat::Crypter::Passthrough.new)
```

## AES ##

`Serkat::Crypter::Aes` is provided by the `sekrat-crypter-aes` gem, and it uses the AES-256-GCM algorithm to encrypt/decrypt the secrets that you manage. To that end, your Ruby must be built against a version of OpenSSL that provides this algorithm.

### Usage ###

```ruby
require 'sekrat'
require 'sekrat/crypter/aes'

confidant = Serkat.manager(crypter: Sekrat::Crypter::Aes)
```
You can take a look at the project for this crypter [here](https://github.com/sekrat/sekrat-crypter-aes-ruby).