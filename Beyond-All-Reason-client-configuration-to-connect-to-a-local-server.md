This guide explains how to configure the Beyond All Reason client "Chobby" to connect to an alternate lobby server, but it is also possible to use an alternate lobby client for this purpose such as [SkyLobby](https://github.com/skynet-gh/skylobby/releases/latest) (in this case, for Windows systems download the `skylobby-windows.msi` asset).

# Step 1: Enable "dev" mode for the Beyond All Reason client (Chobby)

* Start the Beyond All Reason launcher

* Click on `Open Install Directory`

* The File Explorer window that just opened shows the install directory of the launcher (usually `C:\Users\<user>\AppData\Local\Programs\Beyond-All-Reason\data` on Windows)

* In this directory, create a new `Text Document` file named `devmode.txt`. If you are using File Explorer to create the file, you don't need to specify the `.txt` extension as Windows will add it by itself, you just need to enter `devmode` when creating the file.

# Step 2: Configure the Beyond All Reason client (Chobby)

* Launch Beyond All Reason client by clicking on `Start` in the launcher window

* In the menu on the right, select the `Settings` tab, then the `Developer` sub-tab

* In the `Server Address` field, enter the IP address of your local server

# Step 3: Connect to your local server

* In the menu on the left, click on the `Multiplayer & Coop` button, then on the `Battle List` button

* The battleroom corresponding to your local server should appear (named `SPADS (default settings)` by default)