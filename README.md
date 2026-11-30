## Install and configure DevOps Ubuntu box

### Install Ansible
```
sudo apt install ansible -y
```

### How to run playbook
```
sudo ansible-playbook playbook.yml
```

#### Override swap size (optional)
To customize the swap file size from the command line, pass `swap_file_size_gb` using `-e`:
```bash
sudo ansible-playbook playbook.yml -e "swap_file_size_gb=8"
```

#### Passing Multiple Variables
```
sudo ansible-playbook playbook.yml -e "swap_file_size_gb=8 vm_swappiness=20"
```
#### JSON Syntax
```
sudo ansible-playbook playbook.yml -e '{"swap_file_size_gb": 8}'
```

#### Enable/Disable Docker installation (optional)
Install Docker:
```bash
sudo ansible-playbook playbook.yml -e "install_docker=true"
```

#### Enable/Disable Stremio installation (optional)
Install Stremio:
```bash
sudo ansible-playbook playbook.yml -e "install_stremio=true"
```

#### Enable/Disable Google Chrome installation (optional)
Install Google Chrome:
```bash
sudo ansible-playbook playbook.yml -e "install_chrome=true"
```

#### Enable/Disable Google Antigravity CLI installation (optional)
Install Google Antigravity CLI:
```bash
sudo ansible-playbook playbook.yml -e "install_antigravity_cli=true"
```

#### Enable/Disable Google Antigravity IDE installation (optional)
Install Google Antigravity IDE:
```bash
sudo ansible-playbook playbook.yml -e "install_antigravity_ide=true"
```

#### Configure Git User Details (optional)
By default, Git global configuration is set to:
- `user.name`: `Zdenek Jakubec`
- `user.email`: `zdenek.jakubec@gmail.com`

To override Git user details from the command line:
```bash
sudo ansible-playbook playbook.yml -e "git_user_name='Your Name' git_user_email='your.email@example.com'"
```

#### Enable/Disable GRUB Configuration (optional)
Update `/etc/default/grub` (`GRUB_CMDLINE_LINUX_DEFAULT` defaults to `quiet splash amdgpu.dcdebugmask=0x12 amdgpu.ppfeaturemask=0xfff7ffff amdgpu.runpm=0 processor.max_cstate=5`) and run `update-grub`:
```bash
sudo ansible-playbook playbook.yml -e "update_grub=true"
```

To override the kernel parameters as well:
```bash
sudo ansible-playbook playbook.yml -e "update_grub=true grub_cmdline_linux_default='quiet splash'"
```
