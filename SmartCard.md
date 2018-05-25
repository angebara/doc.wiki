SmartCard


[OpenSC wiki](https://github.com/OpenSC/OpenSC/wiki/)

Init de Smartcard

Erase (Make sure you understand what you are doing, as these commands will erase your smart card)
> $ pkcs15-init -E

Initialise pin :
`$ pkcs15-init --create-pkcs15 \`

    `--profile pkcs15+onepin \`
    `--use-default-transport-key \`
    `--pin 0000 \`
    `--puk 111111 \'`

`     --label "Test"`
