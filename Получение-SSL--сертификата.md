SSL сертификаты используются для установки безопасного соединения между клиентом и облачной фермой kassa.beeline.ru.

Есть 2 способа получения SSL сертификата.

1. Сформировать CSR запрос на сайте сервиса [trust.beeline.ru](https://trust.beeline.ru) <br />
  Скачать документ с примером получения сертификата [Документ](https://github.com/CloudKKT/Kassa_Beeline_API/raw/main/doc/%D0%92%D1%8B%D0%BF%D1%83%D1%81%D0%BA_%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82%D1%81%D0%BA%D0%BE%D0%B3%D0%BE_%D0%A1%D0%B5%D1%80%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%82%D0%B0.docx)<br />
  [Ссылка на форму заявки](https://trust.beeline.ru/enroll/Reqsmpld.aspx)<br />
  [Ссылка на инструкции сервиса trust.beeline.ru](https://trust.beeline.ru/support/topic.aspx?id=2)<br />
  При заполнении нужно указать актуальный номер точки продаж G45001.<br />
  Полученный сертификат отправьте на почту Kassa@beeline.ru, в письме укажите ИНН организаций на которые нужно привязать сертификат.<br />

2. Выполнить генерацию Certificate signing request далее CSR<br />

    Далее пример генерации CSR<br />
    Используемое ПО: <br />
    linux-[openssl](https://www.openssl.org/)<br /> 
    Windows10-[Win64 OpenSSL v3.0.0](https://slproweb.com/products/Win32OpenSSL.html) <br />

    Генерация приватного ключа для подписи<br />
      openssl genrsa -aes128 -passout pass:1111 -out client.key 2048<br />
    Команда на генерацию CSR, после запуска нужно последовательный ввести Актуальные данные латиницей<br />
      openssl req -new -key client.key -out client.csr<br />

    Пример данных<br />
    Country Name - RU<br />
    State or Province Name - Moscow<br />
    Locality Name - Moscow<br />
    Organization Name - TestCorp<br />
    Organizational Unit Name - <br />
    Common Name - Ivanov Ivan<br />
    Email Address - IvanovIvan@TestCorp.ru<br />

    После выполнения  команд получил 2 файла client.csr и client.key.<br />
  CSR отправьте на почту Kassa@beeline.ru в письме укажите ИНН организаций на которые нужно привязать сертификат, выпущенный 
  сертификат будет отправлен на почту указанную при генерации CSR.<br />

![Пример](https://github.com/CloudKKT/Kassa_Beeline_API/raw/main/doc/image/make_csr.gif)







 





 