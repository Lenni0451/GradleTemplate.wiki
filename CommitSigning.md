If you want to sign your commits, you need to have a GPG key with the email address you use for your commits.

When using Windows, you can download the GPG for Windows from [here](https://www.gpg4win.org/).\
When using Linux, you'll figure it out yourself `:)`.

After creating a GPG key, you can add it to your git configuration:
```shell
git config --global user.signingkey A1B2C3D4
git config --global commit.gpgsign true
```

It might also be necessary to set the GPG program in the git configuration:
```shell
git config --global gpg.program "C:\Program Files (x86)\GnuPG\bin\gpg.exe"
```

If you want GitHub to show the commits as verified, you need to add the public key to your GitHub account [here](https://github.com/settings/keys).
