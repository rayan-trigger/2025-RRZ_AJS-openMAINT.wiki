# 📦 Prérequis

## Sur système Windows 10/11 :

1. **WSL2** (Windows Subsystem for Linux 2)  
   ```powershell
   wsl --install
   ```
   Redémarrez ensuite la machine.  

2. **Docker Desktop for Windows**  
   - Téléchargez : [Docker Desktop](https://www.docker.com/products/docker-desktop/)  
   - Activez l’option **Use WSL 2** pendant l’installation.  

3. Vérifiez que Docker fonctionne 
   ```powershell
   docker --version
   docker-compose --version
   ```

---

## Sur système Linux

1. **KVM** (Hyperviseur Open Source pour système Linux)

Pour charger le module KVM, différentes commandes sont possibles suivant le processeur de votre machine.

Processeur Intel : 
```
modprobe kvm_intel
```

Processeur AMD : 
```
modprobe kvm_amd
```

Si la commande n'a pas fonctionnée, veuillez exécuter cela : 
```
kvm-ok
```

Pour vérifier si les modules KVM sont actifs, exécutez cette commande : 
```
lsmod | grep kvm
```

Afin de vérifier la propriété de ```/dev/kvm```, exécutez : 
```
ls -al /dev/kvm
```

Et pour finir ajoutez les utilisateurs au groupe KVM.
```
sudo usermod -aG kvm $USER
``` 

## Pour système Apple (MacOS)

### Processeur Intel


### Processeur Apple

---