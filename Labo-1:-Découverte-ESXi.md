Gabrielle Cruz

# Ressources à télécharger:
* ISO de l'hyperviseur [ESXI 7](https://www.vmware.com/products/esxi-and-esx.html)
* ISO de VMware [vSphere](https://customerconnect.vmware.com/evalcenter?p=free-esxi8)
* [ISO CentOS 7](http://centos.cu.be/7.9.2009/isos/x86_64/CentOS-7-x86_64-DVD-2009.iso)
* Le fichier [sha256sum.txt](http://centos.cu.be/7.9.2009/isos/x86_64/sha256sum.txt)

On inclut aussi cette commande sur Windows Terminal/Powershell pour générer un hashfile pour l'ISO CentOS: ```certutil -hashfile CentOS-7-x86_64-DVD-1810.iso```

# Déploiement de l'hyperviseur ESXI 7 sur la machine virtuelle
<details>
<summary>1. Téléchargez un VM (comme VMware) et l'ISO ESXI 7</summary>
<br>

[Lien vers VMWare](https://www.vmware.com/products/workstation-pro/workstation-pro-evaluation.html)

![image de site VMware](https://cdn.discordapp.com/attachments/913185675073970249/1146250168581247017/dlvm.png)

<details>
<summary>Si nécessaire, il faut créer un compte:</summary>
<br>

![Login](https://cdn.discordapp.com/attachments/913185675073970249/1146251101612552272/login.png)
![Register](https://cdn.discordapp.com/attachments/913185675073970249/1146251101612552272/login.png)
</details>

<details>
<summary>N'oubliez pas de télécharger vSphere.</summary>
<br>

![vSphere site](https://cdn.discordapp.com/attachments/913185675073970249/1146252776255524974/vsphere_dl.png)
</details>

</details>

<details>
<summary>2. Créez une nouvelle machine</summary>
<br>

Il faut installer et ouvrir VMware avant commencer cet étape.

On crée une nouvelle machine comme ceci:
![Create VM](https://github.com/GabrielleCruz99Official/AdminReseau/assets/47248597/25a4df6f-daf2-4b2f-992e-7d305daf3260)

Sélectionnez l'ISO VMvisor téléchargé précèdement:
![Choose ISO](https://cdn.discordapp.com/attachments/913185675073970249/1146253540138946701/choose_iso.png)

Et puis, il faut nommer et choisir le dossier où on va installer le VM:
![rename](https://cdn.discordapp.com/attachments/913185675073970249/1146253910751838309/namevm.png)

Sélectionnez la taille maximale ou récommandé:
![size](https://cdn.discordapp.com/attachments/913185675073970249/1146254448725872691/size.png)

Et finalement, il faut vérifier les paramètres de la machine avant le lancer:
![verify](https://cdn.discordapp.com/attachments/913185675073970249/1146254698425368627/confirm.png)

(Si la machine ne se lance pas, vérifier que l'hyperV est bien désactivé avec l'invite de commande en mode admin `bcdedit /enum {current}`. Si l'hyperviseur est en mode auto, utiliser `bcdedit /set hypervisorlaunchtype off` pour désactiver l'hyper v.)
</details>

# Installation des machines virtuelles CentOS7


# template
<details>
<summary>Template</summary>
<br>
Template
</details>
