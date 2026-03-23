# ansible-docmost

To edit secret values in vault.yml:
```shell
ansible-vault edit group_vars/docmost/vault.yml --vault-password-file vault_pass
```

To deploy:
```shell
ansible-playbook -i inventory.ini deploy.yml --vault-password-file vault_pass
```
