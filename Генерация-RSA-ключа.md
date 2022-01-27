При помощи [Nebula.KeysGenerator](https://github.com/CloudKKT/Kassa_Beeline_API/raw/main/files/Nebula.KeysGenerator-1.2.0.0.zip)<br />
![](https://github.com/CloudKKT/Kassa_Beeline_API/blob/main/doc/image/make_keys_generator.gif)<br />
Результатом будет генерация 3х файлов.
rsa_2048_private_key.pem - Будет использоваться для подписи чеков<br />
rsa_2048_public_key.xml - Оправляем на почту Kassa@beeline.ru со списком ИНН к которым нужно привязать ключ.<br />
rsa_2048_private_key.xml - так же можно использовать для подписи чеков.<br />


#Второй способ <br />
openssl genrsa -out private_rsa.key<br />
openssl rsa -in private_rsa.key -pubout -out public_rsa.key<br />

[Онлайн конвертер RSA/XML](https://superdry.apphb.com/tools/online-rsa-key-converter)<br />




