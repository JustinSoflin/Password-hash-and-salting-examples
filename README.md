# Password-hash-and-salting-examples

### Example of Current Database
- vulnerable to immediate compromise and misuse. <br>

| Login       | Password   |
|-------------|------------|
| alice01     | password123|
| bob_admin   | password321|
| charlie_dev | **password**   |
| dana_ops    | **password**   |

<hr/>

### Database with Hashed passwords
- improved security, still vulnerable to reverse-engineering attacks

| Login       | Hashed Password (SHA-256)                                                    |
|-------------|-----------------------------------------------------------------------|
| alice01     | ef92b778bafe771e89245b89ecbc08a44a4e166c06659911881f383d4473e94f       |
| bob_admin   | a20aff106fe011d5dd696e3b7105200ff74331eeb8e865bb80ebd82b12665a07       |
| charlie_dev | **5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8**       |
| dana_ops    | **5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8**       |

<hr/>


### hashed passwords with added salting
- significantly more secure by protecting against precomputed attacks and making hashes unique.

| Login       | Hashed Password (SHA-256 + ```7LGw=3Qo-zah``` salt)                                                    |
|-------------|-----------------------------------------------------------------------|
| alice01     | 7157fea708d72c454db4b3342684f7a2bcbfaa44b97486a644d75c258be5ed1b      |
| bob_admin   | ccd3d6ef2d28f85bf355a9c4c146a341a13a101405f53f1d580a1805991c0a1c      |
| charlie_dev | **5d458c91c9c9d2800c2476e3f52014a498ec39db60cfc063043dbc67dd1a8e58**      |
| dana_ops    | **2e6dddca18942b09cfd31db9fbf9e668842ffc6ada3a100f2be7d006a61bcf97**      |


