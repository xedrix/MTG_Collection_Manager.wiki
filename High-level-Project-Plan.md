Hi there!

# Purpose
This project is intended to be used by Magic: the Gathering players who want to downsize their collection and find out which store will offer them the best price for their list of cards.

## Current Solution
The manual process is either very time intensive or significantly less profitable. Players typically manually search a store's website one card at a time and confirm the amount of cards willing to be purchased, then the price, before deciding to go elsewhere or to sell them the card. This can take hours to days depending on the size of the collection.

# Phase 1 Goal and Scope
The first phase has the goal of automating the scraping of stock and purchase price of a list of cards provided by the user in a similar format to this:

![image](https://user-images.githubusercontent.com/34930703/169718697-aa08fbe8-90de-4604-b759-374ae9d977b6.png)

The scope of phase 1 includes:
* English cards or cards only printed in one language
* Cards with either a collector set number or without multiple artworks and no set number (e.g. Armor Thrull [(a)](https://scryfall.com/card/fem/33a/armor-thrull) [(b)](https://scryfall.com/card/fem/33b/armor-thrull) from Fallen Empires)
* Support for the following store websites: [Face to Face Games](https://buylist.facetofacegames.com/), [401Games](http://www.401games.ca/buylists/mtg) and [Wizard's Tower](https://www.kanatacg.com/buylist)

