<p align="center">
  <img src="assets/demo.svg" width="848" alt="FileSafe console menu, locking, unlocking and settings, with a pixel art dachshund on top">
</p>

FileSafe is a small Windows console program that locks away the files in a folder behind a password. I made it as a learning project.

> [!CAUTION]
> **Make a backup first.** Lock moves your files into one bundle in `%APPDATA%\FileSafe` and deletes the originals. The encryption has never been reviewed, so don't use it on files you can't afford to lose.

## <img src="assets/title-features.svg" width="848" alt="Features">

<img src="assets/features.svg" width="848" alt="Lock, Unlock, Password, Encrypt files, Encrypt bundle, Console menu">

## <img src="assets/title-build.svg" width="848" alt="Build it">

There is no release to download. Open `FileSafe.sln` in Visual Studio (.NET Framework 4.8) and build it.

## <img src="assets/title-use.svg" width="848" alt="How to use">

1. Put `FileSafe.exe` in the folder you want to lock and run it.
2. The first time, choose a password.
3. Pick **Lock** to lock the folder, including its subfolders.
4. Pick **Unlock** and enter your password to get the files back.

Files with `FileSafe` or `Files.bin` in their path are skipped, so don't use it in a folder with that in its name.

## <img src="assets/title-settings.svg" width="848" alt="Settings">

- **Strictly Hide Files:** lock without encrypting the files.
- **Hide and Encrypt Files:** encrypt each file before it goes into the bundle.
- **Encrypt .bin Files:** encrypt the whole bundle.

You can also change your password, encryption key and passphrase here.

## <img src="assets/title-security.svg" width="848" alt="Security">

Remember to keep your password secure and avoid sharing it with unauthorized individuals. If you forget your password, it might be impossible to recover the hidden files, especially if they are encrypted. So, always keep a backup of important files outside of FileSafe if needed.

## <img src="assets/title-license.svg" width="848" alt="License">

MIT, see [LICENSE](LICENSE).

<p align="center">
  <a href="https://github.com/BitMap7487"><img src="assets/footer.svg" width="360" alt="More on my profile"></a>
</p>
