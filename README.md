AWAY FROM HOME
==============
Turn a year of travel into a short vertical (9:16) film.
Everything is in one file: travel_animation.html


FEATURES
--------
- Animated map of your trips, one colour per trip (10 colours, then repeats)
- Kilometre counter and trip count
- Line styles for road, train, flight, walk/cycle and ferry
- White dots with place names
- A closing quote chosen from your travel pattern (20 quotes)
- Your own music
- Video export (MP4 or WebM, depending on the browser)
- Snow effect and post-style preview frame (page only, not in the video)


REQUIREMENTS
------------
- A PC with a recent version of Chrome or Edge
- Internet for the satellite map and web fonts
- No installation needed


HOW TO USE
----------
1. Open travel_animation.html in your browser.
2. Choose your timeline file (.json or .csv).
3. Choose a song (optional).
4. Check the settings, and turn on the quote if you want it.
5. Press Run. The preview plays after the loading bar.
6. Press Preview to watch again, or Export to save the video.
   Keep the tab visible while exporting.

The video is saved to your Downloads folder as
away_from_home_2026.mp4 (or .webm).


GET YOUR TIMELINE (Google Maps)
-------------------------------
Android: Settings > Location > Location services > Timeline >
         Export Timeline data
iPhone:  Google Maps > profile picture > Settings >
         Personal content > Export Timeline data

Menu names may differ between versions.


OR MAKE A CSV FILE
------------------
One stop per line, in date order, with no header needed:

date,latitude,longitude,trip name,travel mode

Example:
2026-02-10,3.139,101.687,Penang,car
2026-02-10,5.414,100.329,Penang,car
2026-06-01,3.139,101.687,Sabah,flight
2026-06-01,5.975,116.072,Sabah,flight

Travel mode is optional: car, train, flight, walk or ferry.
If you use trip names, put one on every line.


SETTINGS
--------
Home coordinates  Example: 3.1390, 101.6870. Leave empty to guess.
                  The guess can be wrong, so type it if trips look odd.
                  Not used to group trips that are named in a CSV.
Year              Default 2026.
Trip distance     How far from home counts as a trip. Default 40 km.
Seconds           Video length, 8 to 120. Default 28.
                  The quote adds 5 seconds.
Satellite map     Turn off for a plain dark background.


PRIVACY
-------
- Your timeline file is read in your browser and is not uploaded.
- The satellite map downloads map images of the areas you visited,
  so the map provider can see which areas were requested.
- The video can show where you live. Check it before posting.


LIMITS
------
- Distances are straight lines between recorded points, so they can
  be shorter than the real road distance.
- Travel types come from Google's guesses and can be wrong.
- Some place names may be missing or show a nearby city.
- The satellite imagery is from 2016.


CREDITS
-------
Map:    Sentinel-2 cloudless by EOX (https://s2maps.eu),
        contains modified Copernicus Sentinel data 2016, CC BY 4.0
Places: GeoNames (https://www.geonames.org), CC BY 4.0
Fonts:  Inter Tight and Cormorant Garamond (Google Fonts)
