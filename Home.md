Welcome to the krakenai wiki!

This is an AI for the [OpenTTD game](https://www.openttd.org)

# Features
* Earns money by using trucks intensively.
* Quick pathfinding. Normally, after a few in-game years all the industries are already served by KrakenAI.
* Tries to earn as much money as possible by choosing proper cargos, station locations, trucks.
* Adjusts number of vehicles to ensure all the produced cargo is taken from industries.
* Builds big stations to avoid traffic jams near industries.
* Supports NewGRF cargo and vehicles.
* Supports saving/loading the game.

# Limitations
* Currently only freight cargo is transported.
* Only trucks are being build, so the limit of vehicles might be hit. Consider raising the cap in settings.

# Installation

I'm going to release a stable version when it's ready to Bananas (also known as "Check online content" in-game menu). For now, you have to copy the files from github manually.

1. Open the OpenTTD game
2. Go to "Check online content" menu
3. Download all the dependent libraries: for now, it's SuperLib in version 40
4. Clone this repository or download a zip and unpack it
5. Copy the whole folder (the one that contains main.nut) to the location where your OpenTTD game looks for AIs.
For example, on Windows it could be Documents/OpenTTD/content_download/ai, on Linux it's ~/.openttd/content_download/ai . You might have to create these folders if they don't exist.
6. That's it! To enable this AI, go to AI/Game Script Settings option in game's main menu.

 
# Screenshots

![A factory from FIRS NewGRF served by KrakenAI](https://github.com/krakeusz/krakenai-dev/raw/master/screenshots/v1/screenshot1.png)

![This is how KrakenAI competes with AdmiralAI (FIRS, easy difficulty)](https://raw.githubusercontent.com/krakeusz/krakenai-dev/master/screenshots/v1/screenshot2.png)