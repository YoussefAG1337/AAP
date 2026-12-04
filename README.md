# AAP + Microsoft Azure — VM Ubuntu + Docker

Lab Ansible Automation Platform : création d'une VM Ubuntu sur Azure puis déploiement d'un conteneur Docker.

## Playbooks

| Playbook | Rôle | Credentials AAP |
|---|---|---|
| `test-azure-connection.yml` | Test lecture seule : liste les Resource Groups | Azure Resource Manager |
| `deploy-vm-docker.yml` | Crée RG, VNet, Subnet, NSG (22 + `app_port`), IP publique, NIC, VM puis installe Docker et lance le conteneur | Azure Resource Manager |
| `destroy-azure-lab.yml` | Supprime le Resource Group complet | Azure Resource Manager |

Inventaire : `localhost ansible_connection=local` (la VM est ajoutée dynamiquement via `add_host`).

## Variables (Job Template de déploiement)

- `vm_admin_password` (obligatoire) : mot de passe de `azureuser`, à fournir via un **Survey AAP de type Password**
  (12+ caractères, 3 types parmi minuscule / majuscule / chiffre / spécial). Utilisé pour créer la VM, puis pour SSH et sudo.
- `docker_image` : `nginx:latest` par défaut.

Autres variables : voir `roles/azure_vm/defaults/main.yml` et `roles/docker_deploy/defaults/main.yml`.

## Collections

Installées automatiquement par AAP depuis `collections/requirements.yml` :
`azure.azcollection` (déjà incluse dans l'EE Red Hat). Docker est piloté via la CLI `docker`, sans collection.

> Toujours lancer `destroy-azure-lab.yml` après les tests pour éviter les frais.
