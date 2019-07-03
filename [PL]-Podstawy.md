Biblioteka implementuje ogólnie znane wzorce EIP(więcej informacji [tutaj](https://www.enterpriseintegrationpatterns.com/patterns/messaging/toc.html))

### Podstawowe pojęcia
* Komunikat(Message) - podstawowa jednostka wymiany informacji w libce, składa się z nagłówków i ciała. 
* Wymiana komunikatów(Exchange) - składa się komunikatu wejściowej(IN) i komunikatu wyjściowej(OUT) - może być obsługiwany przez processor na różne sposoby jako OnlyIn([EventMessage](https://camel.apache.org/event-message.html)) lub InOut([RequestReply](https://camel.apache.org/request-reply.html))
* Procesor - interfejs używany do implementacji konsumentów wymiany komunikatów, w bibliotece jest wiele gotowych procesorów implementujących pewne podstawowe operację np. transformer, pipeline itp.

### Podstawowe procesory:
* [NullProcessor](https://github.com/SAREhub/PHP_Client/blob/master/src/SAREhub/Client/Processor/NullProcessor.php) - po prostu czarna dziura na komunikaty
* [LogProcessor](https://github.com/SAREhub/PHP_Client/blob/master/src/SAREhub/Client/Processor/LogProcessor.php) - loguje cały Exchange 
* [TransformProcessor](https://github.com/SAREhub/PHP_Client/blob/master/src/SAREhub/Client/Processor/TransformProcessor.php) - służy do prostych transformacji wejściowych komunikatów.
* [Pipeline](https://github.com/SAREhub/PHP_Client/blob/master/src/SAREhub/Client/Processor/Pipeline.php) - pozwala na łączenie procesorów i wymianę komunikatów miedzy nimi na tej samej zasadzie co '|' w bashu ([więcej](https://camel.apache.org/pipes-and-filters.html)) 
* [MarshalProcessor](https://github.com/SAREhub/PHP_Client/blob/master/src/SAREhub/Client/Processor/MarshalProcessor.php) - zmienia body wejściowego komunikatu na inny (prostszy) format(np. JSON, XML) żeby móc go wysłać gdzieś dalej(np. przez AMQP)
* [UnmarshalProcessor](https://github.com/SAREhub/PHP_Client/blob/master/src/SAREhub/Client/Processor/UnmarshalProcessor.php) - zmienia body wejściowego komunikatu w prostym formacie(np. JSON, XML) na bardziej złożony(np. w PHP: stdObject, array)
* [SimpleFilterProcessor](https://github.com/SAREhub/PHP_Client/blob/master/src/SAREhub/Client/Processor/SimpleFilterProcessor.php) - pozwala na filtrowanie komunikatów wchodzących za pomocą predykatu
* [MulticastProcessor](https://github.com/SAREhub/PHP_Client/blob/master/src/SAREhub/Client/Processor/MulticastProcessor.php) - pozwala na wysłanie tego samego komunikatu wejściowego do większej liczby podpiętych procesorów, żeby przetworzyć go na różne sposoby
* [Splitter](https://github.com/SAREhub/PHP_Client/blob/master/src/SAREhub/Client/Processor/Splitter.php) - używany do podzielenia(za pomocą wybranej implementacji strategii) ciała komunikatu na części, które są potem przetwarzane po kolei przez podpięty processor 
* [Router](https://github.com/SAREhub/PHP_Client/blob/master/src/SAREhub/Client/Processor/Router.php) - Pozwala na wybranie którą ścieżką(procesorem) przetworzyć komunikat wejściowy za pomocą funkcji routing(zwraca klucz ścieżki)
* [HeaderAppenderProcessor](https://github.com/SAREhub/PHP_Client/blob/master/src/SAREhub/Client/Processor/HeaderAppenderProcessor.php) - Dodaje statyczne nagłówki do komunikatu
* [ExchangeCatcherProcessor](https://github.com/SAREhub/PHP_Client/blob/master/src/SAREhub/Client/Processor/ExchangeCatcherProcessor.php) - "łapie" wszystkie exchange i trzyma jako historię(przydatne przy testowaniu)