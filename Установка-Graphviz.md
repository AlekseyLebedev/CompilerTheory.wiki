Запускаем командную строку в режиме администратора.

    @powershell -NoProfile -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
    choco install graphviz

На все запросы надо отвечать "y".
Если после успешного выполнения первой команды происходит ошибка

    "choco" не является внутренней или внешней командой, исполняемой программой или пакетным файлом.

то перезапускаем командную строку (в режиме администратора).

Приятным бонусом вы получите возможность установить почти любую популярную программу (за исключением, может быть, вьюжал студии) командой choco install programname

Запуск Graphviz реализован в  GraphvizOutput::CGraphvizLauncher

P. S. Если не нравится этот способ - можно просто скачать с сайта и установить.