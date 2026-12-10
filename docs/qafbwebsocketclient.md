# A WebSocket client to an Application Framework Binder

## QAfbWebsocketClient(QObject* parent = nullptr)

Default constructor.

* `parent`: Parent object.

## QAbstractSocket::SocketError error()

Gets and returns the last error code.

## QString errorString()

Gets and returns the last error as a string.

## bool isValid()

Checks if connection is ready or not.

Returns `true` if the connected end is ready to read and write, `false` otherwise.

## void call(const QString& api, const QString& verb, const QJsonValue& arg = QJsonValue(), closure_t closure = nullptr)

Calls an API's verb with an argument.

* `api`: Api to call.
* `verb`: Verb to call.
* `arg`: Argument to pass.
* `closure`: callback function to call at the verb reply

## void QAfbWebsocketClient::sendTextMessage(QString msg)

Sends a text message over the websocket.

This is used for tests only, you should not use this method because it sends text
**as-is**, so you have to follow the binder's protocol by yourself.

* `msg`: Message to send.
