# SMD Basic Functionality

You might find it difficult to navigate the menu options, so here's what each one does.

<details>
<summary><strong>Manage .lua files</strong></summary>
<br>
The main functionality of SMD. It goes through 8 steps.
<br>
<br>

## **1. Input Methods**
*   **Add a .lua file:** Manually import a .lua file that you own.
*   **Choose from saved .lua files:** Every .lua file you add gets saved by SMD, you can find them again through here (usually to update games).
*   **Automatically download a .lua file:** Automatically download a .lua file from either manilua or oureveryday.

## **2. GreenLuma Achievement Toggle via Registry**
> "Would you like Greenluma (normal mode) to track achievements?"
  
GreenLuma is able to track achievements and store them in the registry. Afaik, they can only be viewed by using external apps like Achievement Watcher (You have to use darktakayanagi's fork for GL2025 support).

## **3. IDs from the .lua file get added to the AppList folder**

## **4. DLC Check**

(Check DLC section)
  
## **5. Decryption keys get added to config.vdf**
  
## **6. Lua file gets saved to the 'saved_lua' folder**


## **7. ACF Writing**
> ".acf file found. Are you updating a game..."

Creates/overwrites .acf file for the game. These files basically track the state of a game. You usually don't need to overwrite but it's there just in case.

## **8. Manifest Downloading and Decryption**
The manifest is downloaded, decryption using the decryption key, then moved to the depotcache folder.
</details>

<details>
<summary><strong>Check DLC status of a game</strong></summary>
<br>
There are two types of DLC. Ones that have a depot and ones that don't. SMD calls them <b>DOWNLOAD REQUIRED</b> and <b>PRE-INSTALLED</b> respectively.
  
*   For <b>DOWNLOAD REQUIRED</b>, you'll need to find a .lua that contains keys for that DLC.
*   For <b>PRE-INSTALLED</b>, all you need to do is allow SMD to add them to your AppList folder.
</details>

<details>
<summary><strong>Crack a game (gbe_fork)</strong></summary>
<br>
Basically disconnects a game from Steam so it can run independently. Can also track achievements, and has its own in-game overlay UI.
</details>

<details>
<summary><strong>Remove SteamStub DRM (Steamless)</strong></summary>
<br>
Some games will fail to run because of this DRM, run this to fix that.
</details>

<details>
<summary><strong>Download UserGameStatsSchema (achievements w/o gbe_fork)</strong></summary>
<br>
Uncracked games can use Steam's actual achievement system locally. Use this to create the files needed for that to work. You can view your achievements in the library UI and in-game, but you do need to run Steam in Offline Mode.
</details>

<details>
<summary><strong>Offline Mode Fix</strong></summary>
<br>
GreenLuma has a bug where if you launch Steam while in Offline Mode, it gets stuck. Use this to fix that.
</details>

<details>
<summary><strong>Manage AppList IDs</strong></summary>
<br>
You can view and delete IDs that have been added to the AppList folder here.
</details>

<details>
<summary><strong>Check for updates</strong></summary>
<br>
You can update SMD using this. It's a bit funky though.
</details>

<details>
<summary><strong>Settings</strong></summary>
<br>
You can change settings set by SMD here. They usually get set automatically as you use SMD.
</details>