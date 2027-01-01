# SkyAtlas Map: a guide to the sky in your hand

[Back to the project overview](../README.md)

Your location and the clock determine **what’s above your horizon**. Your phone’s sensors determine **where you’re pointing**. You can also explore manually without a compass or camera.

> **Sun safety:** Never look directly at the Sun or aim binoculars, a telescope or a camera at it without proper solar protection designed for that instrument. Never use the Sun to align the map. An AR overlay offers no eye protection.

## 1. Get started on your phone

Open [SkyAtlas Map](https://skyatlasmap.web.app/) and tap **Open sky map**. Allow location and motion access for automatic tracking. Point the back of your phone skyward and match bright stars to the screen.

You can keep using the browser or tap **Install app** on the home page. If your browser doesn’t offer an automatic prompt:

- **Android:** In Chrome, open **⋮** and choose **Install and create shortcut**, **Install app** or **Add to Home screen**, depending on your version. Confirm installation.
- **iPhone:** In Safari, tap **Share → Add to Home Screen**. Turn on **Open as Web App** if offered, then tap **Add**.

**Check the place name.** Greenwich marked *Example location* isn’t a GPS fix. Tap the name to choose **Use my location**, search for a city or enter decimal degrees. North and east are positive; south and west are negative. Desktop users can save a site locally.

On phones, **≈** marks the nearest listed city within 30 km of your automatic location. The map uses your measured position, not the city center.

The map uses your phone’s elevation reading when available. This approximate height relative to the WGS84 ellipsoid can differ from height above mean sea level. Without a reading, the map uses 0 m, even when **≈** appears. If you select a city yourself, the map uses its approximate GeoNames elevation or a terrain estimate (DEM) when available.

Tap the place name again to enter or correct the elevation in meters. You can enter a negative value or leave the field blank for 0 m. Then apply your changes to the map.

## 2. Find an object and follow it

Drag to explore manually; tap **Compass** to resume tracking. On a keyboard, use the arrow keys and hold **Shift** for smaller steps. Pinch, scroll or use **+ / −** to zoom. Tap the zoom value or press **0** to reset.

Try **Search → M31** (Andromeda Galaxy, also **NGC 224**). Search accepts names, Hipparcos (HIP) star numbers, Messier (M) numbers and NGC designations.

1. Open a result or tap a map symbol for direction, altitude and available brightness or distance information.
2. Tap the bookmark to save to **Favorites** locally. Optional sign-in enables sync when available.
3. Choose **Find in sky**. Manual view turns toward the target. With tracking on, follow the direction indicator. A negative altitude means the object is below the horizon.

The displayed angles describe **the selected target**. Clear it to read your pointing direction.

## 3. Plan a night or change the clock

Open **Observe → Tonight’s sky → Top picks**. Check the viewing time: by day the planner looks ahead to an hour after the Sun descends through −12°, or its lowest point if sooner. It suggests up to six targets at least 10° high: planets, named stars and, in darker skies, deep-sky objects. Higher, brighter objects rank better within each group.

- **Time travel:** Under **Observe**, advance one hour and choose **Apply to map** to see how M31 moves. Times use **your device’s time zone**, even for distant cities. Tap **Go live** to restore the clock.
- **My night:** Choose equipment and duration, optionally favor bookmarks, then preview stops on the map. **Guided tours** only include stops at least 15° high and set the map clock as you go.
- **Upcoming events:** Select a time to preview it or tap the reminder bell. Alerts require the app open and may be delayed in the background. Import the `.ics` file into your calendar for alerts when closed.
- **Sky assistant:** Ask “Where is Jupiter?” Answers use the map site and time shown on opening. Typed questions and calculations stay on-device. Optional AI explanations may require a large download and can contain mistakes.

## 4. How a catalog position becomes a direction

**Right ascension (RA)** and **declination** resemble celestial longitude and latitude. RA runs eastward; 24 hours equal 360°, so 6 hours equal 90°. Declination runs from −90° to +90° relative to the celestial equator.

Stars, constellation lines and deep-sky objects use degrees in the **J2000** reference frame. Astronomy Engine transforms these directions for your site and time, accounting for Earth’s rotation and the slow shift and wobble of its axis (precession and nutation). The map doesn’t extrapolate individual stars’ motion through space, limiting accuracy across centuries.

The map uses your site’s elevation in meters to calculate positions from your viewpoint. It doesn’t model how terrain or buildings block the horizon.

An object’s **altitude** is an angle: 0° on the geometric horizon and 90° overhead. **Azimuth** increases eastward from true north: east 90°, south 180°, west 270°.

**Worked example:** At latitude 40° north, suppose a star’s coordinates for the date are RA 6 h and declination +10°. When local sidereal time (the RA crossing your meridian) reaches 6 h, the star’s hour angle is 6 h − 6 h = 0. At this upper crossing it’s due south, azimuth **180°**, and its altitude is **90° − |40° − 10°| = 60°**.

For any direction split into east, north and up components, altitude is `atan2(up, √(east² + north²))` and azimuth is `atan2(east, north)`. Convert both to degrees and wrap azimuth into 0–360°. Directly overhead, azimuth is undefined.

## 5. Why the map and camera look different

Like a camera, the map projects directions onto a flat screen. Horizontal distance from center equals the focal scale times `right / forward`. Doubling normal map zoom doubles that distance, showing less sky.

Under **Sky settings → Compass perspective**, **Natural** starts at 2.25× and **Wide** at 1×. **Custom** uses the screen’s short-side width and your eye-to-screen distance. Simulated binoculars and telescope views start at 7° and 1.5° respectively. They show framing, not what a particular instrument will resolve.

**AR camera** places predictions over live video; it doesn’t identify stars in the image. It uses the camera’s field of view and accounts for cropping. If the center matches but symbols spread too far apart near the edges, increase **Camera field of view**. Turn AR off for map zoom and simulated optics.

## 6. Compass, motion and true north

The browser reports orientation. SkyAtlas Map calculates where the rear camera points, including tilt and screen rotation. Adaptive smoothing reduces jitter. On Android, if north readings stall during a turn, **Compass + motion** can use relative motion paired with an earlier north reading. Gyroscope-based motion can follow a turn but can’t establish north by itself and may drift.

**Compass reference → Automatic** treats WebKit compass headings and Android Chromium absolute readings as magnetic. For magnetic readings, the app adds local magnetic declination to estimate true north. For example, 85° magnetic plus 5° east gives 90° true. The WMM2025 model uses the actual date, not time travel, and is limited to 2025–2029 and areas with sufficient horizontal magnetic field. Choose **True north** if your device already corrects the heading.

**To align:** Go live, set your site and enable Compass. In **Sky settings → Heading calibration**, choose the Moon or a listed bright star, then **Aim on map**. Center the *real object*, hold steady and tap **Align**. This replaces the previous heading offset. It won’t fix a frozen sensor or an incorrect camera scale.

## 7. Read the forecast and observing score

Open **Weather → Get forecast** to request three forecast days from Open-Meteo. The request sends latitude and longitude rounded to 0.1°. Results are reused in memory for up to an hour. Tap an hour to compare conditions. The score uses the nearest forecast hour within 30 minutes; otherwise it excludes weather.

**The score is observing potential, not a percentage chance of clear skies.** Multiply the following factors by 100 and round the result. Limit each ratio to 0–1.

- **Darkness:** Square the Sun’s depth below the horizon divided by 18°. Daylight gives zero; −9° gives 0.25; −18° or lower gives 1.
- **Moon:** Multiply the illuminated fraction by the square root of the sine of lunar altitude, using zero below the horizon. Round this impact to the nearest percent. The factor is `1 − 0.65 × impact`, with impact expressed as a fraction.
- **Artificial light:** When available, multiply by `1 − 0.75 × local light index` using a 0–1 index. NASA Black Marble 2016 imagery is a proxy, not a current measurement or Bortle class.
- **Weather:** Multiply by the clear fraction and by `1 − 0.6 × rain probability`. Visibility below 15 km scales the score by visibility divided by 15 km. Humidity from 75–100% reduces it by up to 20%; wind from 15–50 km/h by up to 30%, both linearly.

For example, with full darkness, Moon down, no light penalty, 20% cloud, 10% rain chance and no other penalties, the score is **100 × 0.80 × 0.94 = 75.2 → 75**.

**Best stargazing hours** takes up to three highest scores in the next 24 hours from now, then lists them chronologically. The Sun must be at or below −12°, the score at least 20, and neither cloud cover nor rain probability 100%.

## 8. What the predictions can tell you

**Stars and deep sky.** Smaller magnitudes mean brighter objects. Zoom reveals fainter stars; daylight, moonlight and extra atmosphere near the horizon reduce contrast. M31’s magnitude 3.4 combines light spread over the galaxy, so expect a faint patch. Olaf Frohn’s D3-Celestial supplies stars and constellations; David Nash’s HYG v4.1 adds stars and distances. Cities come from GeoNames.

**Planets and Moon.** Astronomy Engine calculates positions for the date from your observing site rather than Earth’s center. This shift, called parallax, matters particularly for the nearby Moon. The illuminated percentage describes the lit fraction of its disk. Map altitudes omit atmospheric refraction; sunrise, sunset, moonrise and moonset use the upper edge and an atmospheric correction. Hills and buildings aren’t included.

**Events.** Meteor shower suggestions balance the expected annual peak, darkness and height of the radiant, the direction meteors appear to come from. They don’t predict individual meteors. Listed planetary conjunctions use matching ecliptic longitude and separation within 6°, not necessarily the instant of closest approach. Solar eclipse searches are local; lunar eclipse peaks are checked against your horizon.

**Satellites.** Satellites are on by default. You can toggle them under **Observe**. Open **Tonight’s sky → ISS passes** to plan a sighting. Satellite.js projects CelesTrak orbital data forward or backward. Positions are flagged as stale beyond 48 hours from the orbit’s reference time and omitted beyond seven days. The ISS search covers up to 72 hours, requiring a fully sunlit station at least 10° high and the Sun at least 6° below your horizon. Brightness isn’t guaranteed.

**Comets, asteroids and Ceres.** For 2025–2031 UTC, the map estimates positions between NASA/JPL Horizons samples using positions and velocities. **Orbit updates** can fetch recent IMCCE Miriade estimates without sending your location. The map adjusts Earth-centered positions for your site locally. A marker predicts direction, not comet brightness or tail length.

## 9. Offline use, privacy and troubleshooting

Before traveling, load the map online and test airplane mode. The cached map and built-in calculations can work offline. Photos and globe textures may need a first online visit. Fresh weather, orbit downloads and favorites sync need Internet access.

Usage analytics are optional. Voice search may send audio to your browser’s speech service. **Observe → Snapshot** exports the map without the camera image, location label or journal notes.

- **Wrong sky?** Check the site, device clock and **Go live**. Compare a bright object well above the horizon.
- **Tracking stuck?** Clear the target and enable **Live map diagnostics**. Hold the phone upright toward the horizon. Physically turn yourself and the phone a quarter turn to the right, keeping the same tilt. Azimuth should increase about 90° (320° becomes 50°). Don’t just rotate the screen into landscape. A correct change with a constant offset suggests alignment; little change suggests a sensor problem. Move away from metal and magnetic cases, check motion permissions and restart Compass.
- **Camera unavailable?** Check camera permission and close other apps using it. Manual view still works without sensor access.

[Ask a question](https://github.com/userbox020/skyatlasmap/issues/new?template=question-en.yml) or [report a bug](https://github.com/userbox020/skyatlasmap/issues/new?template=bug-en.yml). GitHub requires sign-in and issues are **public**. Include your device model, browser and steps to reproduce. Never share coordinates or private information, including in screenshots.
