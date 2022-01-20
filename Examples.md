Examples
--------

### Print variable

    $ dockerenv -c $CONTAINER_ID --var TLS_CLIENT_CERT get > escaped.pem
    $ cat escaped.pem | replace_slash_n_with_newline | openssl x509 -noout -text -in -

Assuming `TLS_CLIENT_CERT="-----BEGIN CERTIFICATE-----\nMIIFYT..."`:    

    $ dockerenv -c $CONTAINER_ID tls verify --cert TLS_CLIENT_CERT --key TLS_CLIENT_KEY