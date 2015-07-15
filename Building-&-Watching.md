You'll be doing most of your magic work inside the `./src` folder. When you want to test out the app, just run:

```bash
gulp build:darwin64
gulp build:linux32
gulp build:linux64
gulp build:win32
```

You'll find all your neat stuff inside the `./build` folder. You can also use the watch tasks to make development easier:

```bash
gulp watch:darwin64
gulp watch:linux32
gulp watch:linux64
gulp watch:win32
```

As you edit files in `./src`, they will be re-compiled and moved into the `build` folder. If your app is running, it will automatically refresh.