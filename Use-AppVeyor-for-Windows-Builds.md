If you don't have a Windows machine at hand, you can use [AppVeyor](http://www.appveyor.com/).

1. Sign up and create a project for your repository.
2. Configure `appveyor.yml` with your own secret keys. I've set it up so that it downloads the cert required to sign the app from Amazon S3. More about secret variables [here](http://www.appveyor.com/docs/build-configuration#secure-variables).
3. Whenever you push a commit in a branch named `deploy`, AppVeyor will automatically start the build. All the files in the `./dist` folder will be uploaded as artifacts, available for you to download from the build page.

    I don't have a `deploy` branch locally, whenever I want to build a commit I just push the master/develop branch:

    ```bash
    git push origin master:deploy
    ```