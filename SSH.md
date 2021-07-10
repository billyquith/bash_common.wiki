
# Generating keys

## Cygwin & Github

Using Git BASH or Cygwin.

    mkdir ~/.ssh
    ssh-keygen -t ed25519 -C "your_email@example.com"

In Cygwin `~/.ssh/config`. Note we are referencing the private key here. The public one is registered in user settings in Github.

    Host github.com
        IdentityFile ~/.ssh/id_ed25519

