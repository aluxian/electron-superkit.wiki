Edit `src/package.json` with your desired app name and info.

Replace the images in `./resources` with your own. You can use the existing `design.sketch` as a template if you like to use Sketch.

> Note that some fields are used by Gulp tasks (e.g. homepage is used in `pack:linux{32,64}:{deb,rpm}`). If you really want to remove one of them, search the files for that field name and test every build to make sure it didn’t break anything.