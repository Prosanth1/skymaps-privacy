# Atlas: Weather & Night Sky privacy policy

Last updated December 1, 2026.

Atlas: Weather & Night Sky, called Atlas on your Home Screen and Skymaps before December 2026, is a weather and
stargazing app. The list of services below is every hostname the app contacts.

## The short version

Atlas has no account, no advertising and no tracking. Three things leave your phone beyond the requests each
screen needs, and you control each one:

- **Anonymous usage stats**, on unless you turn off Share Usage Stats: which screens and features get used, sent to
  the app's own stats server with no identifier for you or your device.
- **Notifications from the Atlas server**, only if you turn on weather or sky notifications: a push token and the
  area you get alerts for, rounded to about 1 km (0.7 mile), so warnings reach you even with the app closed.
- **Think of a Place games**, if you agree to share them: the ones Atlas guesses and the ones it gets wrong. They are kept against a random access key for your install,
never your name, email or an account, and you can delete them from the app. Game Center is also your choice, and off
until you turn it on. Steps from Apple Health, if you turn them on for your trips, are read on the device and never
leave it.

## What stays on your device

Your pinned places, settings, observing log, and what Think of a Place has learned from your games and the places
you taught it. They live in the app's storage, are not sent to any server of ours, and are removed when you delete
the app. iCloud device backups include them under Apple's terms. The access key for the Atlas server (described
below) is kept in the phone's keychain, on this device only, and is not included in backups.

Versions before 2026.43.4 also kept Home, Work and saved driving destinations on the phone. Updating to 2026.43.4
deleted them, and the app no longer has maps or driving.

**Steps from Apple Health.** If you tap Show Steps on a trip or on the Trip Passport, Atlas asks Apple Health for
permission to read two things: your step count and your walking and running distance. Nothing is asked before that
tap. Atlas reads them only for your trips' days, adds them up on the device and shows them on those screens. It
never writes anything to Health, keeps the totals only in memory while the app is open, and never sends your steps
to any server, ours or anyone else's. They are not used for advertising, sold, or shared. You can turn the access off
at any time in Settings, Privacy & Security, Health, Atlas.

**Sample trips.** Until you remove them, the Trips tab and the Trip Passport show a few made-up sample trips beside
your own, clearly labeled, with made-up weather and steps that are built into the app. Showing them contacts no service
and reads nothing from Health, and a shared passport picture leaves them out.

**Sky Journal.** While Remember Each Day is on (Settings, General, Sky Journal), Atlas notes which place your
iPhone was in each day, so the journal can show your own year of weather and sky, trips included. It uses only the
locations the app already gets: the Weather tab loading your location, and, if you turned on Keep Location Current
While Traveling, the moves iOS already reports for it. It asks for no new permission and does no extra tracking. Each
place is kept rounded to about 1 km (0.7 mile), with its town's name (never a street address), the days you were
there and the names of weather alerts in force there. It is kept only on this device, in a folder of its own, and is
never sent to our server or shared. To name a place's town, the app uses the same Apple lookup the Weather tab makes
for your location. Clear Sky Journal History deletes it, and turning the switch off stops it. To fill in each day's
weather, the app asks Open-Meteo for those dates at a point on its weather grid, about 28 km (17 miles) across,
the same way it asks for any place's weather, and those answers are not kept in the app's network cache; the
journal itself is worked out on the phone.

**Garden and Lawn.** Crops you mark as planted are kept only on this device, each with the day you marked it and
the place rounded to about 1 km (0.7 mile), so frost warnings can name them. Clear Planted Crops (Settings, General,
Garden and Lawn) removes them. Frost dates, hardiness zones and ground water hardness are built into the app, so
looking them up sends nothing. The soil type found for a place is kept on the device, by the place rounded to about
1 km (0.7 mile), so it is asked for once.

**Recent place searches.** The place search remembers the last five places you picked that aren't saved, so you
can pick them again. They are kept only on this device and are never sent anywhere. Clear in the Recent heading, or
swiping one away, removes them. Searching itself goes to Apple Maps, as it always has.

The Why screen can shorten the National Weather Service's forecast discussion using Apple's on-device model. That
happens on the phone, with text the app already downloaded, and nothing is sent anywhere.

## What leaves your device

- **Your location, if you allow it**, as a coordinate sent with weather and map requests. It is not stored with
  anything that identifies you. You can decline and search for places instead.
- **Places you search for**, sent to Apple Maps.
- **Trips you plan** stay on your device. Their weather is asked for the destination's coordinate from the same
  weather services as any other place.
- **Anonymous usage stats, unless you turn them off** (Settings, General, Privacy, Share Usage Stats). The app
  sends which tab, screen or feature was used (for example, the radar opened or a trip created, never which place),
  the outcome of a Think of a Place game (who won and how many questions, never the place), whether a plan is
  active and which plan a purchase was, and once a day a few settings: background style, palette, voice, units,
  weather source and which tabs are on. With them go the app version, iOS version, language and device model, and a
  random number for the current session that lives only in memory and is replaced after an hour without use. No
  location, place name, search, anything you type, or identifier for you, your device or your install is ever
  sent. They go to `stats.protes.fyi`, the developer's own server (running Aptabase), which works out a country and
  region from the connection's address and keeps those, never the address itself. It also keeps a daily count of
  visitors, made from the address and the app's version line under a code that changes every day, so the same
  phone can't be followed from one day to the next. Stats are kept up to five years, are seen only by the
  developer, and are never shared or sold. Turning the switch off stops them at once and drops anything waiting
  to be sent. Widgets and the Apple Watch send none.
- **Notifications from the Atlas server, if you turn them on.** See "Notifications" below for exactly what the
  server keeps.
- **Plans and purchases.** If you subscribe to an Atlas plan, Apple handles the purchase under its own terms; the
  app never sees your payment details or Apple Account. The app checks which plan you have on the phone. The only
  places your plan goes are the usage stats (whether a plan is active, and which plan a purchase was) and, with
  notifications on, the Atlas server, so it sends only the notifications your plan includes.
- **Beta feedback, in test builds only.** Send Beta Feedback opens an email to the developer in your own mail app.
  Nothing is sent until you send it, and it carries what you write, any screenshots you attach, and the app
  version, device model, iOS version and language, which the screen shows before you send.
- **What's Next picks, from earlier versions only.** Versions before 2026.43.4 had a What's Next screen for voting
  on ideas, which sent the features you picked with your install's access key and a random install number. The
  screen is gone and the app sends no picks now. Updating to 2026.43.4 deleted the picks and the install number
  kept on the phone, and the server deleted every pick it had received on October 24, 2026.
- **Think of a Place games, won or lost, if you agree.** Before the first game would be shared, a one-time sheet
  explains what is shared and asks: Share to Help Atlas or Don't Share. Nothing is sent before you choose, and the
  Help Atlas Learn switch, on the game's start screen and on the "Which Place Was It?" screen, turns it off at any
  time, including for games still waiting. Earlier versions shared only the games Atlas got wrong; if you
  agreed then, the sheet asks once more, on the first game Atlas guesses, before any of those is shared. A shared
  game holds the place (or, for a place that isn't in Atlas's list, its name from Apple Maps, its country and
  its position rounded to about 11 km), your answers, whether Atlas won, and how many guesses it used, with your
  access key and a random install number used only by Think of a Place. Your location, anything you type, and any place name with
  numbers in it (such as a street address) are never sent. Unsent games wait on the phone for up to 30 days. Once a
  day at most, the app downloads everyone's combined totals, which carry nothing about you.

No other identifier for you, your device or your install is sent anywhere. Only requests to the Atlas
server carry the install's access key, and only the notification registration carries a push token.

## The services Atlas contacts

- **Weather and forecasts:** `api.weather.gov`, Apple WeatherKit, `open-meteo.com` (including its air quality,
  archive and ensemble endpoints), `www.spc.noaa.gov`, `services.swpc.noaa.gov`, and `services.arcgis.com` for
  the EPA's AirNow air quality monitors near a place in the US, Canada and Mexico, asked for by its position
  rounded to about 1 km (0.7 mile).
- **Sky Journal:** `archive-api.open-meteo.com` and `api.open-meteo.com` for the weather of the days in it, asked
  for by a grid point about 28 km (17 miles) across and the dates, and `services.swpc.noaa.gov` for the planetary
  Kp, the same for everyone.
- **Trip Passport:** `historical-forecast-api.open-meteo.com`, and `archive-api.open-meteo.com` for trips before
  2022 or days it lacks, for the weather each past trip's days actually had, asked for by the trip destination's
  position and dates. The Passport itself is worked out on the phone.
- **Tides and surf:** `api.tidesandcurrents.noaa.gov` and `www.ndbc.noaa.gov`. Their station lists are
  downloaded whole and the nearest station is found on the phone, so only a station number is sent. The wave
  forecast comes from `api.weather.gov` for a point a few kilometers offshore of the place shown.
- **Hazards:** `earthquake.usgs.gov`, `volcanoes.usgs.gov`, `services3.arcgis.com` (wildfire).
- **Radar:** `opengeo.ncep.noaa.gov` (radar images), `mapservices.weather.noaa.gov` (warnings, forecast
  amounts, fronts, station winds, the temperature map, tropical storm cones and winds), `nowcoast.noaa.gov` (satellite, lightning), `geo.weather.gc.ca` (lightning in Canada, asked for the area of the map shown), `www.nhc.noaa.gov` and `www.gdacs.org` (the tropical storms, each list the same for everyone),
  `satepsanone.nesdis.noaa.gov` (smoke), `services.arcgis.com` (the EPA's AirNow air quality map and its monitors, the
  same for everyone), `services3.arcgis.com` (wildfires in view) and `mesonet.agron.iastate.edu` (the 12-hour forecast; the storm cells, one file for everyone),
  asked for the area of the map shown. `digital.weather.gov` (the Weather Service's sky cover forecast, for the
  Clear Tonight layer) is asked for the area of the map shown, and, for a spot you tap, for a box about 3 km
  (2 miles) across around it. The soil temperature layer asks `gibs.earthdata.nasa.gov` (NASA's soil temperature
  map) for the area of the map shown, and, for a spot you tap, for a box about 6 km (4 miles) across around it,
  and `api.open-meteo.com` for the soil temperature now at that spot, rounded to about 11 km (7 miles).
- **Garden and Lawn:** `api.open-meteo.com` for the soil temperature, soil moisture and air temperature at the
  place, rounded to about 1 km (0.7 mile). For the soil type, when the Garden and Lawn screen is opened: in the US
  `sdmdataaccess.sc.egov.usda.gov` (the USDA's soil survey) and elsewhere, or when it has no answer,
  `rest.isric.org` (ISRIC SoilGrids), each sent the place rounded to about 1 km (0.7 mile). Where there are no
  frost dates, the place's 30-year averages from `archive-api.open-meteo.com`, the same request Monthly Averages
  makes.
- **Dark sky:** `gibs.earthdata.nasa.gov`, NASA's night-lights map tiles for the area around the place shown. Drive
  times to darker skies come from Apple Maps.
- **Skiing:** the list of ski areas is built into the app, so finding the ones near a place sends nothing. For a
  resort near the place shown, in ski season, for a resort picked on the Skiing screen (which lists those within
  about 100 miles), and for a trip's destination resort in any month: `api.open-meteo.com` for its forecast at its
  base and summit, asked for by the resort's own position; `overpass-api.de` (OpenStreetMap) for its trail map,
  asked for by the resort's area; in the US, `wcc.sc.egov.usda.gov` (the USDA's SNOTEL snow stations), whose station
  list is downloaded whole and searched on the phone, so only a station number is sent; and `api.avalanche.org` for
  the avalanche danger map, downloaded whole for everyone. Only resort coordinates are sent, never yours, though
  asking about a resort says the place shown, or a trip's destination, is within about 100 miles of it.
- **Think of a Place and notifications:** `flights.protes.fyi`, this app's own server, described below.
- **Usage stats:** `stats.protes.fyi`, the developer's own stats server, described above.
- **Plans:** Apple's App Store, for the plans, their prices, purchases, Restore Purchases, Redeem Code and
  managing a subscription, all under Apple's terms.
- **Game Center, only if you turn it on** (Awards, in Think of a Place): Apple's Game Center receives the awards you
  have earned and three totals, games won, best win streak and places taught, under your Game Center account and
  Apple's terms. Who can see them follows your Game Center settings. No place, answer or location goes to Game
  Center, and nothing from Game Center reaches the Atlas server. The app also reads your own awards and totals
  from Game Center, on your iPhone, to show them on the Awards screen. Signing out of Game Center in Settings stops
  both.
- **Sky:** `celestrak.org`.
- **Places:** Apple Maps, for place search, the name of the place at a coordinate, parks, beaches and other places to go
  near the place shown, and the maps in Think of a Place. When the app isn't in English, Think of a Place also asks Apple Maps for
  the name of a city Atlas is about to guess, to show it in your language. Directions to a spot open in the Apple Maps or Waze app, which receive
  only the destination, under their own policies; Atlas has no navigation of its own.

Each receives only what its request needs: almost always a coordinate or something you typed. A link to a source's
own page, such as a weather alert or a volcano observatory, opens in your browser.

## The Atlas server

`flights.protes.fyi` is a small server run by the developer. Its name is historical: it was built to look up flight
schedules, and the app no longer has any flight features. Today it holds Think of a Place's shared answers and, for
installs that turn them on, what it needs to send notifications.

**Access keys.** To use the server, the app first proves with Apple's App Attest that it is a genuine copy of
the app. The server then issues the install a random access key, not derived from you, your phone or any Apple
identifier. App Attest tells the server only that the app is genuine. A device that can't use App Attest doesn't use
the server, and the app says so.

**What it stores:**

- For each install: the public half of its App Attest key, Apple's attestation receipt, a fingerprint of its
  access key, and when the install registered and was last issued a key.
- How many times a day each install asked for an access key and downloaded Atlas's totals, kept seven days.

**Think of a Place.** Games are not kept as games. For each place and question, the server keeps your install's
latest answer (one voice per install, for the 150 places it played most recently), plus the places your games named
that aren't in Atlas's built-in list, ones you taught or that Atlas guessed (name, country and position rounded to
about 11 km, up to 30). Beside them: games won and lost, the install number its first game came with, when your install first and
last sent a game, when each answer was last given, games sent per day (kept seven days), and whether the install was
left out for sending far more than a person plays or the same answer every time. What it shares with players is
totals only: how many installs gave each answer, once at least three have, and taught places once at least three
installs taught the same one within about 25 km. From these totals it also works out, and shares, how many installs
played each place and each country (once at least three have), and how consistently players answer each question. No key, install number or individual answer is ever shared. The
developer sees the same totals, which installs were left out, and can keep a taught name out of them. Your answers
are kept until you delete them or the game is retired.

**Forget What Atlas Learned** (Settings, Tabs) deletes everything tied to your install's games, including any sent
under its install number before it had an access key, or, for games sent since November 2026, with the same install number under an earlier access key the app replaced: answers, taught places, game counts and games sent per day.
The app retries until the server confirms. After the app is deleted and installed again on the same iPhone, Forget
still reaches the games sent with the install's access key, which stays in the phone's keychain. It may not reach games
sent from earlier versions under the install number alone, before the install had an access key, because that number
is removed with the app. On another iPhone, or once the keychain no longer holds the key (after the phone is erased,
for example), the app gets a new access key, and Forget cannot reach games sent with the old one. Just before
the delete, your latest answers and taught places are added to plain counts that hold no key, install number or date, so Atlas keeps what it learned without anything pointing back to you. Each count has a
ceiling, and installs left out for spam add nothing. So that one install counts once however often it deletes and
plays again, the server keeps a scrambled marker for each answer or taught place it added. A marker holds no key,
install number, place, position or date, and can only be matched by the server when the same install sends the same
answer again; a marker also records an install left out for spam, so deleting does not undo that. Forget does not
delete the install's App Attest key and access key fingerprint, which the app needs to keep using the server; the
daily counts of key requests and downloads go after seven days as usual.

**Notifications.** See "Notifications" below.

**Not stored:** your precise location, and your IP address beyond ordinary connection handling. Traffic passes through
Cloudflare, which handles addresses under its own policy.

Nothing the server holds is shared with or sold to anyone.

## Notifications

Your phone makes its own weather alerts, sky events, the morning digest and the rain countdown, as it always has.
**If you turn on weather or sky notifications**, the app also registers your iPhone with the Atlas server, so
they reach you within about a minute, even with the app closed. In the US, severe weather warnings are sent this way
to everyone who turns notifications on; Northern Lights alerts come with the Atlas Night plan, and rain soon and the
Rain Countdown on the Lock Screen with the Atlas Day plan (Atlas Max includes both).

**What the server keeps for this:** the iPhone's Apple push token; the National Weather Service zone and county codes
for where your phone is; that place rounded to two decimal places (about 1 km, or 0.7 mile), never your precise
location; which of these notifications are on, your alert settings, and which plan the install has; the Rain
Countdown's own push token while one is showing; and which alerts, which aurora night and which rain it already
sent, so nothing arrives twice. It is kept against the install's access key, never a name or account.

**How the server uses it:** it checks your rounded place against the Weather Service's active warnings
(`api.weather.gov`, one list for everyone), the aurora's reach (`services.swpc.noaa.gov`, the same for everyone)
and rain forecasts for that rounded place (`api.weather.gov` in the US, `api.met.no` elsewhere, and Apple
WeatherKit), and sends notifications through Apple's push service. Each of those receives only the rounded place
or nothing about you at all.

**How long:** while these notifications are on. Turning them all off deletes the registration at once. Deleting the
app stops the push token working, and the server deletes a registration as soon as Apple reports its token gone, or
30 days after the app last registered, whichever comes first.

## Children

Atlas is not directed at children and collects nothing that could identify anyone.

## Changes

The date at the top changes with any update, and any change to what leaves your device is called out in the app's
What's New screen.

## Contact

replyprasanth@gmail.com
