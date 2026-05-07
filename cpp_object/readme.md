# CTigerDemon (C++ usage)

This document explains how to use the `CTigerDemon` class included in this folder.

Overview
- `CTigerDemon` is a small Qt `QObject` component that checks the installed (offline) version of a software and compares it with the online version found in a JSON index. It emits signals to report update availability or errors.

Public API (summary)
- Constructor: `CTigerDemon(const QString name, QString version, QObject* parent = nullptr)` — `name` is the software name to look for in the online index, `version` is the local/offline version.
- `void checkUpdate()` — performs the check and emits either `updateResult(bool hasUpdate, const QString& newVersion)` or `updateError(int errorCode)`.
- `QString get_version()` — returns the offline/local version provided at construction.

Signals
- `updateResult(bool hasUpdate, const QString& newVersion)` — emitted when the check finishes. If `hasUpdate` is true, `newVersion` contains the available online version; otherwise `newVersion` contains the online version found (or an empty string).
- `updateError(int errorCode)` — emitted when an error occurs. `errorCode` follows the internal `set_online_version()` return codes (see Notes).

Notes and behaviour
- Network: the class uses `QNetworkAccessManager` and `QEventLoop` to perform synchronous requests. Both `sate_connection()` and `set_online_version()` block the calling thread while waiting for network replies.
	- Do not call `checkUpdate()` from the GUI/main thread in production — it can block the UI. Run `CTigerDemon` from a worker thread or adapt the class to use asynchronous signals/slots.
- Default index URL: the class contains a default `url` pointing to the Arrera distribution index on GitHub:

	https://raw.githubusercontent.com/Arrera-Software/distribution/refs/heads/main/index.json

	To change this URL either edit the `url` member in `ctigerdemon.h` or subclass the class and provide a setter.

- Return codes used internally by `set_online_version()`:
	- `1` : OK — connected, JSON parsed, software found and version retrieved
	- `-1`: No internet connection
	- `-2`: Other error (network error, invalid JSON, or software not found)

Usage example
```cpp
#include "ctigerdemon.h"
#include <iostream>

// create (for example inside a QObject-derived class)
CTigerDemon* demon = new CTigerDemon("myApp", "1.2.3", this);

connect(demon, &CTigerDemon::updateResult, this, [](bool hasUpdate, const QString &newVersion){
	if (hasUpdate) {
		std::cout << "Update available: " << newVersion.toStdString() << std::endl;
	} else {
		std::cout << "No update. Online version: " << newVersion.toStdString() << std::endl;
	}
});

connect(demon, &CTigerDemon::updateError, this, [](int error){
	std::cerr << "CTigerDemon error: " << error << std::endl;
});

// run the check
demon->checkUpdate();
```

.pro (qmake) snippet
Add the following lines to your project's `.pro` file to ensure the required Qt modules are available and that `ctigerdemon` files are built and processed by moc:

```
QT += core network
CONFIG += c++11

HEADERS += cpp_object/ctigerdemon.h
SOURCES += cpp_object/ctigerdemon.cpp
```

If your project is a GUI application that already uses `widgets` or `gui`, keep the existing `QT` entries and add `network`.

Suggestions
- For non-blocking behaviour, consider moving `CTigerDemon` to a `QThread` or refactoring to use the asynchronous `finished()` signal from `QNetworkAccessManager` and handle replies without a local `QEventLoop`.
- Consider adding a setter for the index URL and a timeout parameter to make the component more flexible.

Files
- `ctigerdemon.h` — header with class declaration (moc required because of `Q_OBJECT`).
- `ctigerdemon.cpp` — implementation.

If you want, I can also provide a small non-blocking wrapper that runs the checks on a worker thread and forwards results to the main thread.
