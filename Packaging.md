## OS X

Pack the app in a neat .dmg:

```bash
gulp pack:darwin64
```

This uses [node-appdmg](https://www.npmjs.com/package/appdmg) which works only on OS X machines. There's an issue about making it cross-platform [here](https://github.com/LinusU/node-appdmg/issues/14).

## Windows

Create an installer. This will also sign every executable inside the app, and the setup exe itself:

```bash
gulp pack:win32:installer
```

Or, if you prefer, create a portable zip. This will also sign the executable:

```bash
gulp pack:win32:portable
```

### Linux

Create deb packages:

```bash
gulp pack:linux32:deb
gulp pack:linux64:deb
```

Create rpm packages:

```bash
gulp pack:linux32:rpm
gulp pack:linux64:rpm
```