OpenPGP

Liens :
matériel :
[Token & Smartcard OpenPGP](https://www.floss-shop.de)

soft :
[The GnuPG Smartcard HOWTO](https://www.gnupg.org/howtos/card-howto/en/smartcard-howto.html)

[Gestion des clés : ECC25519](https://www.gniibe.org/memo/software/gpg/keygen-25519.html)

> ange@debian9-1:~$ gpg2 --expert --full-gen-key

> ange@debian9-1:~$


Changer le type de clé par défaut
> \> gpg-connect-agent "SCD SETATTR KEY-ATTR --force 1 22 ed25519" /bye

> \> gpg-connect-agent "SCD SETATTR KEY-ATTR --force 2 18 cv25519" /bye

> \> gpg-connect-agent "SCD SETATTR KEY-ATTR --force 3 22 ed25519" /bye


Changer les PIN Admin et user (commencer par admin)
> gpg --card-edit' -> 'admin' -> 'passwd


[Générer les clés sur la clé physique](https://www.gnupg.org/howtos/card-howto/en/ch03s03.html)

[Déplacer les clés gpg locales vers la clé physique **(pas bon)**](https://www.gnupg.org/howtos/card-howto/en/ch05.html)

[Déplacer les clés gpg locales **une par une** vers la clé physique **(bon)**](https://www.gnupg.org/howtos/card-howto/en/ch05s02.html)

Utiliser nos clés :

[chiffrer /déchiffrer](https://blog.suumitsu.eu/chiffrerdechiffrer-des-fichiers-avec-gpg/)

chiffrer un fichier d'un émetteur vers un destinataire :

> \>gpg -aseu expediteur@exemple.com -r destinataire@exemple.com fichier.txt

déchiffrer un fichier :
> gpg fichier.txt.asc

