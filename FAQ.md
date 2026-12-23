# FAQ

**How do I install it?**
Unzip the [release](https://github.com/huseyincancalti/TabGroup-Master/releases), open `chrome://extensions`, enable **Developer mode**, click **Load unpacked** and select the folder. It is made for Chrome, Edge, Brave and Vivaldi.

**Do I need Python?**
Only for the optional native host, which adds importing closed or saved groups and a file backup outside the browser profile. The extension works without it.

**Where are my groups stored? Is anything sent to a server?**
They are stored in the browser's extension storage, with an optional copy in your browser's sync storage. There is no TabGroup Master server, account or telemetry.

**How do I keep my groups safe?**
Use **Export JSON** in the Dashboard. With the native host, a backup file is also written outside the browser profile, on Windows under `%LOCALAPPDATA%\TabGroupMaster`.

**Import or Test Connection keeps disconnecting. What can I do?**
This is usually a leftover host process: end `python.exe` or `pythonw.exe` in Task Manager, reload the extension and press **Test Connection** again. Your saved groups are not affected.

**How do I update?**
Export a JSON backup, unzip the new release over the same folder and press reload on `chrome://extensions`.

**Is it free?**
Yes. It is MIT-licensed, with no payment or account.
