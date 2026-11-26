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

## web_server

Scripts for working with a web server (nginx).

- `0-transfer_file`: Bash script that copies a file to a server with scp.
- `1-install_nginx_web_server`: Bash script that installs nginx and serves a
  page containing Holberton School.
- `3-redirection`: Bash script that configures nginx so /redirect_me returns
  a 301 redirect.
- `4-not_found_page_404`: Bash script that configures a custom 404 page.

## load_balancer

Scripts for a redundant web stack.

- `0-custom_http_response_header`: Bash script that configures nginx with a
  custom X-Served-By header holding the hostname of the server.
- `1-install_load_balancer`: Bash script that installs HAProxy and sends
  traffic to web-01 and web-02 with a roundrobin algorithm.
