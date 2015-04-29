Чтобы использовать в XPath функцию `chk:check_rights` вначале нужно добавить все возможные права через функцию `DefineGroupRights($library, $group, \@actions)`.

Пример:

    my $engine = new TurboXSLT;
    my @actions = ("read", "write");
    $engine->DefineGroupRights("library", "group", \@actions);

Перед каждой трансформацией нужно указать актуальные группы через функцию `SetUserContext($library, \@groups)`.

Пример:

    my $st = $engine->LoadStylesheet($XSLT);
    my @groups = ("group");
    $st->SetUserContext("library", \@groups);
