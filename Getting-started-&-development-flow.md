While creating this SuperKit, I tried to automate as much as possible with Gulp tasks. That's why development is a breeze even with all the building and compiling required.

> The `&` symbol is a placeholder for `{darwin64,linux32,linux64,win32}`, i.e. the platform you're running or want to build for.

#### 1. Getting started

Clone or fork SuperKit. I'm still making lots of changes to it, so it's important to keep yourself up to date.

If you fork it, you'll already have a remote called `upstream` that points to the SuperKit repository. If you prefer to clone it, you should create an `upstream` remote yourself to merge new changes easily:

```bash
git remote add upstream git@github.com:Aluxian/electron-superkit.git
git merge upstream/master
```

More info from GitHub: [Syncing a fork](https://help.github.com/articles/syncing-a-fork/).

#### 2. Edit the info

Edit `src/package.json` with your app name and info.

Note that some fields are used by Gulp tasks (e.g. homepage is used in `pack:linux{32,64}:{deb,rpm}`). If you really want to remove one of them, search the files for that field name and test every build to make sure it didn’t break anything.

#### 3. First build

Run `gulp build:&` and open the app from the `./build/&` folder to make sure it works.

#### 4. Source files

Now, try to understand how the files in `./src` are structured and what each of them does, because this is the folder where you’ll spend most of your time working. The Electron docs might also help.

Run `gulp watch:&` and Gulp will build the app and then launch it. It will keep watching your files in `./src` and whenever you make a change, the files will be re-compiled and the app will refresh.

#### 5. Release 

When you’re ready to release, replace the image files in `./resources` with your own and run `gulp pack:&`. You can use the existing `design.sketch` for templates if you like to use Sketch.
