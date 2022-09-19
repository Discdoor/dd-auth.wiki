`dd-auth` uses the BCrypt hashing algorithm to hash and verify passwords.

BCrypt has been chosen because it has been proven to be one of the most cryptographically sound algorithms out there right now. That said, some tradeoffs have to be made to leverage BCrypto to its maximum potential/effectiveness.

Namely:
 * Compared to more conventional (Sha256) algorithms, more computing power is generally needed to effectively hash a password.

 * In our case, we require 13 rounds of BCrypt to effectively hash user passwords. This number of rounds has been found to be "just-right", where the speed of computation in relation to security has been effectively leveraged.

 * Single core performance of the target deployment server is critical.