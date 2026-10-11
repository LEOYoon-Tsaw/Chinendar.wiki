# 華曆／華暦／화력／Chinendar

<a href="https://apps.apple.com/us/app/chinendar-chinese-calendar/id1587810157?itscg=30200&itsct=apps_box_badge&mttnsubad=1587810157" style="display: inline-block;"><img src="https://toolbox.marketingtools.apple.com/api/v2/badges/download-on-the-app-store/black/en-us?releaseDate=1682553600" alt="Download on the App Store" style="width: 245px; height: 82px; vertical-align: middle; object-fit: contain;" /></a>

<img height="100%" alt="Banner-en" src="https://github.com/user-attachments/assets/be8e0bf2-0121-452c-a2a2-3c135796297e" />
    
## Backgrounds

Chinese calendar is a celestial calandar. The 2 most important rules are:

* New moon marks the start of a month
* Winter Solstice must fall in the Month 11

The average length of a month is 29.53 days, and length of a year is 365.25, the cannot divide each other, so comes leap month. Leap month does not have an Even Solar Term in it. Traditionally, leap month is calculated between the beginning of the new moon day to the day before the next new moon day, but this is local time dependent, in different timezone, new moon day may shift by up to 1 day, so the leap month can be very different whe calculated in different timezone. A way to eliminate locality is to calculate leap month between the exact new moon moments, thus leap month will be global, and does not depend on the local time. In this app, user can choose from either of the 2 methods.

Chinese time is consisted of Hours, Quarters and Subquarters. One Chinese hour is 2 hours. One Quarter is 100th of a day, which is 14.4 minutes. The 12 Hour and 100 Quarters consists of major time telling, by saying x Quarters after x Hour. Since 14.4 min is not a whole divider of 2 hours, 1 Quarter is further divided into 6 Subquarters, which is 2.4 minutes. Subquarter is the greatest common divisor of Hour and Quarter.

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
<img height="300" alt="Mac" src="https://github.com/user-attachments/assets/595fb3bc-23dd-44dc-aef3-6ef5637a82d8">
<img height="300" alt="iPhone" src="https://github.com/LEOYoon-Tsaw/Chinendar/assets/4469383/67eaeb29-8592-4985-bd70-40ff9e772994">
<img height="300" alt="Watch" src="https://github.com/LEOYoon-Tsaw/Chinendar/assets/4469383/87372c75-e901-46f3-8006-319240f86fd6">
</p>

The circles from outermost to innermost are Year, Month, Day, Hour. Each will progress as time goes by. On the year ring, 24 Solar Terms and all New Moons and Full Moons are indicated by ticks. If any of these celestial event fall in a given month/day/hour, they are marked by a semi-sphese on the inner circles as well. At the center is the text description of the date and time.

The Ecliptic positions of Mercury, Venus, Mars, Jupiter, Saturn and Moon are also shown as marks on the outer-most ring. Sunrise, sunset, and moonrise, moonset are marked in the 2 inner most rings. Geographic location is needed for this calculatioin, so the app will ask for permision upon first launch. If you feel unconfortable about reading location, you can also provide it manually.

Many UI elements are configurable, like the color of the rings and marks, along with the displayed date, time, location, and timezone.
Location and timezone are **not** stored anywhere, while other configurations like the colors will be stored so that they can be used upon next launch.

### Widgets
<p align="middle">
<img height="300" alt="Mac Widgets" src="https://github.com/LEOYoon-Tsaw/Chinendar/assets/4469383/1461ad5d-f17f-4457-9956-2c1e52682dc2">
<img height="300" alt="iPhone Widgets" src="https://github.com/LEOYoon-Tsaw/Chinendar/assets/4469383/c1d21762-83bc-457d-a9c8-e29f72ff3a14">
<img height="300" alt="Watch Widgets" src="https://github.com/LEOYoon-Tsaw/Chinendar/assets/4469383/9fc0379a-c683-4af1-b18d-6dd7ba9db145">
</p>

Widgets are supported on all eligible platforms. On mac and iOS devices, widgets are similar to the main App UI, so you can glance all information anywhere you choose. On watch and iOS lock screens, widgets provide count downs for moon phase and solar terms, as well as intraday events like sunrise if location service is enabled.

## Feature Highlights

### Siri & Shortcuts
There are both pre-built Siri command and also ability to customize workflow via Shortcuts.

<img height="160" alt="Siri Shortcuts" src="https://github.com/user-attachments/assets/12990990-3cbf-4840-93ec-1bed9e3fee9d">

3 pre-built command are:
1. Open Chinendar App: `Open Chinendar`
2. Convert a date to Chinendar date: `Chinendar date`, `What date is it in Chinendar`
3. Check the date & time of next event: `Chinendar next event`, `Chinendar next <Solar Term/Moon Phase/Sunrise or Sunset/Moonrise or Moonset>`

All these can also be uses in customized shortcut, with the ability to add parameters to narrow down results.

### Date Lookup

<img height="270" alt="Global Time Wall" src="https://github.com/user-attachments/assets/df04d174-58cc-4304-9bab-60b3833616c6">

In settings - Date, you can either select a Gregorian date and check the corresponding Chinese calendar date, or the reverse, specify a Chinese calendar date and check what Gregorian date it falls into.

### Cross-Device Sync

<img height="300" alt="Global Time Wall" src="https://github.com/user-attachments/assets/588b4d27-130a-46fa-b7fc-d4dc70ed29d5">

Themes you create are synced through your iCloud account, so you can easily use your favorite theme everywhere. You can also export themes to txt files, as well as import form files, a great way to share wonderful themes with other people.

### Global Time

<img height="240" alt="Global Time Wall" src="https://github.com/user-attachments/assets/47b1ba86-bc97-4e8a-bca8-d7ad6a19f853">

Chinendar allows you to view multiple local times at once, each of which you can choose the timezone, apparent or standard time, hour format location info etc. Any holiday in a local time will be displayed alongside the date and time as well. This feature is called "Time Wall", available to all devices including the watch.

### Reminders

<img height="150" alt="Reminders" src="https://github.com/user-attachments/assets/04dc3b0b-043c-4765-b2cf-d5c2ce3b997f">

You can add reminders by Chinendar date or Solar Term, so that when the time comes, you will get system notification for it. Reminders can either be set on the exact time or with advancement. And they can be organized in groups for easy management. To access this feature, go to settings then open Reminders.

## License

This app is open source and licensed under the [GPL v3.0](https://www.gnu.org/licenses/gpl-3.0.en.html).
