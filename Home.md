# 華曆／華暦／화력／Chinendar

<a href="https://apps.apple.com/us/app/lunar-time/id1587810157?itsct=apps_box_badge&amp;itscg=30200" style="display: inline-block; overflow: hidden; border-radius: 13px; width: 120px; height: 40px;"><img src="https://tools.applemediaservices.com/api/badges/download-on-the-app-store/black/en-us?size=250x83&amp;releaseDate=1682553600" alt="Download on the App Store" style="border-radius: 13px; width: 120; height: 40px;"></a>

## Backgrounds

Chinese calendar is a celestial calandar. The 2 most important rules are:

* New moon marks the start of a month
* Winter Solstice must fall in the Month 11

The average length of a month is 29.53 days, and length of a year is 365.25, the cannot divide each other, so comes leap month. Leap month does not have an Even Solar Term in it. Traditionally, leap month is calculated between the beginning of the new moon day to the day before the next new moon day, but this is local time dependent, in different timezone, new moon day may shift by up to 1 day, so the leap month can be very different whe calculated in different timezone. A way to eliminate locality is to calculate leap month between the exact new moon moments, thus leap month will be global, and does not depend on the local time. In this app, user can choose from either of the 2 methods.

Chinese time is consisted of Hours, Quarters and Subquarters. One Chinese hour is 2 hours, but they are divided into Small Hours, which corresponds to 1 hour. One Quarter is 100th of a day, which is 14.4 minutes. The 24 Small Hour and 100 Quarters consists of major time telling, by saying x Quarters after x Small Hour. One Quarter is further divided into 6 Subquarters, which is 2.4 minutes. Subquarter is the greatest common divisor of Small Hour and Quarter.

Besides calendar, the positions of the 5 major solar planets plus the Moon on elliptical plane, plus sunrise, sunset, moonrise, moonset time are also important elements in Chinese calendar. These planet positions, especially Jupiter and Saturn, are traditionally used to take note of the year. Here, they are marked by colored squares on several rings.

## Information displayed

1. Chinese calendar month, day, hour and quarter
2. Ecliptic positions of Mercury, Venus, Mars, Jupiter, Saturn and Moon
3. Exact moments of New Moon, Full Moon, and 24 Solar Terms
4. Sunrise, set, astronomical noon and midnight, as well as moonrise, set, and at meridian time
5. Several lunar date holidays can be displayed either in status bar or one-line widget: 1.1, 1.15, 2.2, 3.3, 5.5, 7.7, 7.15, 9.9, 8.15, 10.15, 12.8, 12.30

## Supported Platforms

Chinendar can run on macOS, iOS, iPadOS, watchOS and visionOS

<p align="middle">
<img height="300" alt="Vision" src="https://github.com/LEOYoon-Tsaw/ChineseTime/assets/4469383/265ee9fd-74d4-4aa8-988f-66e420732591">
<img height="300" alt="Mac" src="https://github.com/LEOYoon-Tsaw/ChineseTime/assets/4469383/c15d5a36-550a-4688-a4da-870df479b0b0">
<img height="300" alt="iPhone" src="https://github.com/LEOYoon-Tsaw/ChineseTime/assets/4469383/c0823ef4-eb33-437d-80b2-ca25cac63a9b">
<img height="300" alt="Watch" src="https://github.com/LEOYoon-Tsaw/ChineseTime/assets/4469383/123731a6-9dc2-41f8-b666-442c30e66b08">
</p>

The circles from outermost to innermost are Year, Month, Day, Hour. Each will progress as time goes by. On the year ring, 24 Solar Terms and all New Moons and Full Moons are indicated by ticks. If any of these celestial event fall in a given month/day/hour, they are marked by a semi-sphese on the inner circles as well. At the center is the text description of the date and time.

The Ecliptic positions of Mercury, Venus, Mars, Jupiter, Saturn and Moon are also shown as marks on the outer-most ring. Sunrise, sunset, and moonrise, moonset are marked in the 2 inner most rings. Geographic location is needed for this calculatioin, so the app will ask for permision upon first launch. If you feel unconfortable about reading location, you can also provide it manually.

Many UI elements are configurable, like the color of the rings and marks, along with the displayed date, time, location, and timezone.
Location and timezone are **not** stored anywhere, while other configurations like the colors will be stored so that they can be used upon next launch.

### Widgets
<p align="middle">
<img height="300" alt="Mac Widgets" src="https://github.com/LEOYoon-Tsaw/ChineseTime/assets/4469383/3452636c-6200-4c8f-9225-6750f2f564a9">
<img height="300" alt="iPhone Widgets" src="https://github.com/LEOYoon-Tsaw/ChineseTime/assets/4469383/9a51f212-2aef-49f0-8b35-bf9654cd0dd5">
<img height="300" alt="Watch Widgets" src="https://github.com/LEOYoon-Tsaw/ChineseTime/assets/4469383/6c7bfa5b-d71b-400c-ac03-9ed3e7f00db1">
</p>

Widgets are supported on all eligible platforms. On mac and iOS devices, widgets are similar to the main App UI, so you can glance all information anywhere you choose. On watch and iOS lock screens, widgets provide count downs for moon phase and solar terms, as well as intraday events like sunrise if location service is enabled.

## Cross-Device Sync

Themes you create are synced through your iCloud account, so you can easily use your favorite theme everywhere. On mac, you can export themes to txt files, as well as import form files, a great way to share wonderful themes with other people.

## License

This app is open source and licensed under the [GPL v3.0](https://www.gnu.org/licenses/gpl-3.0.en.html).
