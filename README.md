# wallet

Go wallet service for Crypto Pay: keys, signing, chain I/O, and payment watching.

This process is the only place that signs. The internal API assigns an address, signs or broadcasts a named payment, and reports chain status. It has no operation that returns a seed or a private key.

The wallet listens on an internal network only. It is not published to the public internet. The platform API is the only caller, and it uses a credential that cannot export keys.

This repository currently holds this README. Signing code is not in the tree yet.
