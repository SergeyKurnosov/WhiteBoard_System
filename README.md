# Server/HUB
https://github.com/SergeyKurnosov/Whiteboard_WEB_Server

# Android client
https://github.com/SergeyKurnosov/Whiteboard_Android_Client

# Desc client
https://github.com/SergeyKurnosov/Whiteboard_DESC_Client

# Web client
https://github.com/SergeyKurnosov/Whiteboard_WEB_CLient


# Список задач . Выполнить в указанный период : (21.12.2026 - 27.12.2026)
DONE (кроме Android (MessagePack не поддерживает Java))             1 ускорить отправку и прием данных ( разобрать бинарный протокол MessagePack )

DONE (особенности механизма на Java. Обработано)                    2 исправить рваные линии при приеме данных у Android клиента ( если у других клиентов кисть большой толщины ) 

DONE (проблем не было)                                              3 у каждого клиента обработать оповещение(в чате) об успешном/неуспешном подключении к серверу/хабу при запуске

DONE (проблем не было)                                              4 на стороне сервера/хаба отображать текущие чаты

DONE (при работе обнаружился дублирующее подключение . Обработано)  5 при успешном подключении у всех остальных клиентов должно быть оповещение(в чате) кто подключился (для начала в качестве ника использовать ID подключения SignalR) 
