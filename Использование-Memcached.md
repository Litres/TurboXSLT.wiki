Для активации Memcached используется функция TurboXSLT::EnableExternalCache(list). Пример:

    $engine = new TurboXSLT;
    $engine->EnableExternalCache("--SERVER=localhost");

Формат аргумента `list` доступен в документации к функции [memcached()](http://docs.libmemcached.org/libmemcached_configuration.html#memcached) библиотеки libmemcached.
