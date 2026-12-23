# Contributing

Bug reports, ideas and pull requests are welcome.

## Report a bug

Open an [issue](https://github.com/huseyincancalti/TabGroup-Master/issues/new) and include:

- Extension version, browser and browser version, operating system
- The steps that lead to the problem
- A screenshot (hide tab titles and addresses you do not want to share)
- For import or backup problems, whether the native host is installed and what **Test Connection** says

## Suggest a feature

Open an [issue](https://github.com/huseyincancalti/TabGroup-Master/issues/new) that says what you want to do and why.

## Send a pull request

There is no build step. Open `chrome://extensions`, enable **Developer mode**, click **Load unpacked** and select the repository folder. After a change, press reload on the extension card.

Check the syntax of the files you changed:

```bash
node --check background.js
python -m py_compile NativeHost/tabgroups.py
```

Export a JSON backup of your own groups before testing, or use a separate browser profile.

Branch from `main` (for example `fix/search-highlight`). In the pull request, say what changed, why, and how you checked it.

## Contact

karakedidub@gmail.com
