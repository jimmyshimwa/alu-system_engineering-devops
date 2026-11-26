# alu-system_engineering-devops

This repository contains my system engineering and DevOps projects.

## ssh

Scripts and configuration for working with SSH keys and servers.

- `0-use_a_private_key`: Bash script that connects to my server as the
  ubuntu user using the private key `~/.ssh/school`.
- `1-create_ssh_key_pair`: Bash script that creates a 4096 bit RSA key
  pair named `school`, protected by a passphrase.
- `2-ssh_config`: SSH client configuration that uses the private key
  `~/.ssh/school` and refuses password authentication.

## Author

Jimmy Shimwa
