The Gulp tasks were designed to do everything for you, from building to publishing.

| Name                            | Description
| ------------------------------- | -----------
| build:&                         | Used to move assets and edit properties of some files, depending on the platform.
| clean:build:&                   | Clean the build folder (remove the default app that ships with Electron).
| clean:dist:&                    | Remove files in dist and make sure the directory exists.
| compile:&                       | Compile, process and move your code into the build folder.
| download:&                      | Download the Electron framework. Cache the files, then unzip them and move them into the build folder.
| kill:&                          | Kill the app if already running. Depends on the platform it is ran on.
| pack:&                          | Create the installers/packages. These also handle app signing.
| publish:github                  | Upload the dist files to GitHub.
| purge:{build,cache,dist}        | Abolish the chosen directory.
| resources:{darwin,linux,win}    | Process the resources and move them to the build folder.
| watch:&                         | Compile and move the source files into the build directory every time they change. This uses livereload.

Here's how the dependency tree looks like:

![](https://raw.githubusercontent.com/Aluxian/electron-superkit/master/docs/tasks.png)

The `&` symbol is a placeholder for `{darwin64,linux32,linux64,win32}`.