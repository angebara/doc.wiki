Réf. : [GnuPG et authentification SSH](https://linuxfr.org/users/spack/journaux/gnupg-et-authentification-ssh)


[Authentification de serveurs SSH par certificats](https://social.incenp.org/display/6e391d5510554513b7d0f6b384453420)

Une note rapide sur une fonctionnalité bien utile de OpenSSH qui, bien que documentée dans les pages de manuel, ne semble pas très connue : l’utilisation de certificats, et non pas seulement de clefs publiques, pour authentifier les serveurs (ou les clients, mais je ne parlerai ici que des serveurs).

Générez une paire de clefs qui servira d’autorité de certification pour tous vos serveurs :

> $ ssh-keygen -f ca


Utilisez la clef privée de cette paire pour signer les clefs publiques de vos serveurs :

> $ ssh-keygen -s ca -I servername -h -n servername.example.org server-key.pub


Installez le certificat généré (servername-cert.pub) sur votre serveur et indiquez à sshd de le présenter aux clients en ajoutant la ligne suivante dans le fichier sshd_config :
HostCertificate servername-cert.pub


Côté client, copiez la clef publique de l’autorité de certification (ca.pub) dans le fichier ~/.ssh/known_hosts, en la faisant précéder du mot-clef @cert-authority et des noms d’hôtes pour lesquels cette autorité est valide :
@cert-authority *.example.org ssh-rsa AAAAB3NzaC1y[â€¦]


Cette seule ligne suffira désormais à authentifier tous les serveurs du domaine example.org dont la clef a été ainsi signée. D’une part, cela rend le fichier ~/.ssh/known_hosts beaucoup plus court (appréciable si vous avez beaucoup de serveurs), et d’autre part, cela permet de renouveler les clefs des serveurs sans craindre de générer de fausses alertes du côté des clients (il suffit de signer la nouvelle clef au même titre que l’ancienne).

Voit aussi :
[How To Create an SSH CA to Validate Hosts and Clients with Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-create-an-ssh-ca-to-validate-hosts-and-clients-with-ubuntu)