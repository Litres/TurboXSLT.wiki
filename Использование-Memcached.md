Для активации Memcached используется функция `TurboXSLT::EnableExternalCache(list)`. 

Пример:

    $engine = new TurboXSLT;
    $engine->EnableExternalCache("--SERVER=localhost");

Формат аргумента `list` доступен в документации к функции [memcached()](http://docs.libmemcached.org/libmemcached_configuration.html#memcached) библиотеки libmemcached.

Чтобы задать префикс у ключа используется функция `SetCacheKeyPrefix(prefix)`. Ее нужно вызывать до трансформации (до вызова Transform), и установленное значение остается для всех последующих вызовов.

Пример:

    my $st = $engine->LoadStylesheet($XSLT);
    $st->SetCacheKeyPrefix("prefix");

При записи значения в Memcached устанавливается время жизни в 20 минут.