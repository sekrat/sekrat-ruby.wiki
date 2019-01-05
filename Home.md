This is the wiki for the Ruby implementation of the Sekrat embedded encrypted key/value store.

## Glossary ###

* ***Manager*** - An API that coordinates operations for a Warehouse and a Crypter to securely store and retrieve secrets
* ***Crypter*** - An object that knows how to `encrypt` and `decrypt` data
* ***Warehouse*** - An object that knows how to `store` data, `retrieve` data, and provide a list of secret `ids`
* ***Secret*** - A named chunk of textual data that you want to keep under your hat

## Basics ##

To use Sekrat, you'll basically want to instantiate a Manager (via `Sekrat.manager`) with a Warehouse and a Crypter. If you don't feel like providing a Warehouse, then the default is used (`Sekrat::Warehouse::Memory`). Likewise, there is also a default Crypter (`Sekrat::Crypter::Passthrough`) if you don't care to specify one.

That said, it's a really, really bad idea to use the defaults, so it's a very good idea to check out both the [[Warehouse Implementations]] page as well as the [[Crypter Implementations]] page. These pages both list the implementations that exist for their respective topic as well as usage instructions for them.

After your Manager is set up, you can call `yourmanager.ids` to get the list of IDs for all secrets that are stored in the Warehouse that it manages. You can also call `yourmanager.put("id", "encryption key", "the secret data to store")` to record a new secret (in this case the "id" secret). Finally, you can call `yourmanager.get("another id", "another encryption key")` to retrieve a secret.