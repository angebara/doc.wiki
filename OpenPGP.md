OpenPGP

Liens :
matériel :
[Token & Smartcard OpenPGP](https://www.floss-shop.de)

soft :
[The GnuPG Smartcard HOWTO](https://www.gnupg.org/howtos/card-howto/en/smartcard-howto.html)

[Gestion des clés : ECC25519](https://www.gniibe.org/memo/software/gpg/keygen-25519.html)

`> ange@debian:~$ gpg2 --expert --full-gen-key`
`> gpg (GnuPG) 2.2.5; Copyright (C) 2018 Free Software Foundation, Inc.`
`> This is free software: you are free to change and redistribute it.`
`> There is NO WARRANTY, to the extent permitted by law.`

`> gpg: répertoire « /home/ange/.gnupg » créé`
`> gpg: le trousseau local « /home/ange/.gnupg/pubring.kbx » a été créé`
`> Sélectionnez le type de clef désiré :`
`>    (1) RSA et RSA (par défaut)`
`>    (2) DSA et Elgamal`
`>    (3) DSA (signature seule)`
`>    (4) RSA (signature seule)`
`>    (7) DSA (indiquez vous-même les capacités)`
`>    (8) RSA (indiquez vous-même les capacités)`
`>    (9) ECC et ECC`
`>   (10) ECC (signature seule)`
`>   (11) ECC (indiquez vous-même les capacités)`
`>   (13) Clef existante`
`> Quel est votre choix ? 9`
`> Sélectionnez le type de courbe elliptique désiré :`
`>    (1) Curve 25519`
`>    (3) NIST P-256`
`>    (4) NIST P-384`
`>    (5) NIST P-521`
`>    (6) Brainpool P-256`
`>    (7) Brainpool P-384`
`>    (8) Brainpool P-512`
`>    (9) secp256k1`
`> Quel est votre choix ? 1`
`> Veuillez indiquer le temps pendant lequel cette clef devrait être valable.`
`>          0 = la clef n'expire pas`
`>       <n>  = la clef expire dans n jours`
`>       <n>w = la clef expire dans n semaines`
`>       <n>m = la clef expire dans n mois`
`>       <n>y = la clef expire dans n ans`
`> Pendant combien de temps la clef est-elle valable ? (0)`
`> La clef n'expire pas du tout`
`> Est-ce correct ? (o/N) o`

`> GnuPG doit construire une identité pour identifier la clef.`

`> Nom réel : Ange BARA`
`> Adresse électronique : ange.bara@exemple.net`
`> Commentaire :`
`> Vous avez sélectionné cette identité :`
`>     « Ange BARA <ange.bara@exemple.net> »`

`> Changer le (N)om, le (C)ommentaire, l'(A)dresse électronique`
`> ou (O)ui/(Q)uitter ? o`
`> De nombreux octets aléatoires doivent être générés. Vous devriez faire`
`> autre chose (taper au clavier, déplacer la souris, utiliser les disques)`
`> pendant la génération de nombres premiers ; cela donne au générateur de`
`> nombres aléatoires une meilleure chance d'obtenir suffisamment d'entropie.`
`> De nombreux octets aléatoires doivent être générés. Vous devriez faire`
`> autre chose (taper au clavier, déplacer la souris, utiliser les disques)`
`> pendant la génération de nombres premiers ; cela donne au générateur de`
`> nombres aléatoires une meilleure chance d'obtenir suffisamment d'entropie.`
`> gpg: /home/ange/.gnupg/trustdb.gpg : base de confiance créée`
`> gpg: clef F115353ED0C4C426 marquée de confiance ultime.`
`> gpg: répertoire « /home/ange/.gnupg/openpgp-revocs.d » créé`
`> gpg: revocation certificate stored as '/home/ange/.gnupg/openpgp-revocs.d/BD8A850DEE47AB09C941C93DF115353ED0C4C426.rev'`
`> les clefs publique et secrète ont été créées et signées.`

`> pub   ed25519 2018-05-28 [SC]`
`>       BD8A850DEE47AB09C941C93DF115353ED0C4C426`
`> uid                      Ange BARA <ange.bara@atos.net>`
`> sub   cv25519 2018-05-28 [E]`

`> ange@debian9-1:~$`
