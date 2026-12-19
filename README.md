A weather 9 day forecast generator when given a zip code or city name. Can be hosted or locally run through a browser.

## How the forecast is built

Every number is a blend of several independent forecasts, lined up hour by hour:

- **NWS gridded forecast** (api.weather.gov) – the official forecast, edited by local forecasters. Leads on temperature, wind, amounts, and snow level.
- **National Blend of Models** (via Open-Meteo) – NOAA's calibrated blend. Leads on chance of precipitation, precipitation type, and thunder.
- **HRRR/GFS, ECMWF, ICON, GEM** (via Open-Meteo) – individual model runs. They fill gaps, cover days eight and nine, and give the "sources" range shown under each value.
- **Storm Prediction Center outlooks** – the severe thunderstorm chance for the point, timed to the hours when storms are most likely.

Outside the U.S. only the four global models are available, and thunder and severe chances are estimates.

Daytime is 6 AM to 6 PM and nighttime is 6 PM to 6 AM the next morning. Chance of rain, snow, and ice is the chance of measurable precipitation multiplied by the chance it falls as that type.

## Icons

The icons are the 98-06 TWC icon pack in `assets/`. They are animated in the browser: the page separates the raindrops, snowflakes, lightning, and sun in each original image and moves them on a canvas. No artwork is replaced. If the page is opened straight from disk (`file://`) the browser blocks that step and the icons stay still, so use a local web server to see the animation.

Everything lives in `index.html`; there is no build step.
