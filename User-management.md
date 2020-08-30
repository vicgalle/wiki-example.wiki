## Basic new users stuff

* Creating a user:
`sudo useradd -m sam  -s /bin/bash`

   `-m` is used to create their `home`.

   `-s` specifies the terminal interpreter.

* Setting the password:
`sudo passwd sam`

* Deleting the user:
`userdel -r sam`

    `-r` will also remove its `home` contents.


