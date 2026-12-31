# Les Fruits Defendus Deployment Playbooks

<center>

[![Hippocratic License HL3-FULL](https://img.shields.io/static/v1?label=Hippocratic%20License&message=HL3-FULL&labelColor=5e2751&color=bc8c3d)](https://firstdonoharm.dev/version/3/0/full.html)

</center>

This repository contains the Ansible playbooks used to deploy the development
server for Les Fruits Defendus.

# Getting Started

## Preamble steps (configuring a pristine server)

These steps (handled by the `preamble.yml` playbook) are to be run on a server
that has just been installed but not yet configured.

- Ensure that you have access to the default admin user (`debian` for Debian 
  servers)
- (optional) Configure your SSH client to use that user and the correct SSH key
  when connecting

  An example config in `~/.ssh/config` might look like this:

  ```
  Host 192.168.13.12
    User debian
    IdentityFile /home/user/.ssh/identities/debian@192.168.13.12
  ```

  Where:

    - `192.168.13.12` is the remote host
    - The `User` value is the default admin user (`debian` for Debian servers)
    - The `IdentityFile` is the path to the appropriate private SSH key 

      > [!NOTE]
      > If you are using an SSH agent (for example if you use a hardware key)
      > you should point to the corresponding _public_ key instead.
    
    - Copy the `inventories.example` folder:

      ```sh
      cp -r inventories.example inventories
      ```

    - Fill out the files found therein. The comments in the files should provide
      enough guidance on what they should contain
