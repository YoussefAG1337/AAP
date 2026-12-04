# AAP + Microsoft Azure — VM Ubuntu + Docker

Lab Ansible Automation Platform : création d'une VM Ubuntu sur Azure puis déploiement d'un conteneur Docker.

## Playbooks

| Playbook | Rôle | Credentials AAP |
|---|---|---|
| `test-azure-connection.yml` | Test lecture seule : liste les Resource Groups | Azure Resource Manager |
| `deploy-vm-docker.yml` | Crée RG, VNet, Subnet, NSG (22 + `app_port`), IP publique, NIC, VM puis installe Docker et lance le conteneur | Azure Resource Manager + Machine (`azureuser` + clé privée SSH) |
| `destroy-azure-lab.yml` | Supprime le Resource Group complet | Azure Resource Manager |

Inventaire : `localhost ansible_connection=local` (la VM est ajoutée dynamiquement via `add_host`).

## Extra vars (Job Template de déploiement)

```yaml
vm_ssh_public_key: "ssh-ed25519 AAAA... ansible-lab"   # obligatoire
docker_image: nginx:latest
```

Autres variables : voir `roles/azure_vm/defaults/main.yml` et `roles/docker_deploy/defaults/main.yml`.

## Collections

Installées automatiquement par AAP depuis `collections/requirements.yml` :
`azure.azcollection`, `community.docker`.

> Toujours lancer `destroy-azure-lab.yml` après les tests pour éviter les frais.
