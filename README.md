# LPU Girls Hostel Mess Menu PWA

Live App: https://lpu-girls-mess-menu.vercel.app

Built by Mayank Jindal (Reg. No. 12614166) in partnership with Vanshdeep Singh Rajawat (Reg. No. 12627490).

This Progressive Web App replaces the static LPU Girls Hostel circular PDF with an offline-first schedule that shows what is currently serving, when the next meal starts, and what dishes are scheduled across the full two-week menu rotation.

## Features

- **Live Meal Status and Countdown**: Displays the active meal (Breakfast, Lunch, Evening Snacks, or Dinner), time remaining until closing or next opening, and manual or automatic switching between Working Day and Sunday/Holiday timings.
- **Two-Week Menu and Seasonal Dishes**: Covers all 14 days (Sunday 1 through Saturday 2) from the official Girls Hostel Mess Menu PDF, automatically resolving seasonal North and South Indian vegetables by month (Aug-Oct, Nov-Feb, Mar-May).
- **Search, Filters, and Bookmarks**: Filter by North Indian or South Indian counters, search dishes across both weeks, and bookmark favorite dishes locally.
- **Meal Reminders and Calendar Export**: Configure local reminder alerts before meal openings and download a `.ics` recurring meal schedule for phone calendars.
- **Special Food Services Guide**: Explains Soft Food Facility, Packed Breakfast, Lunch Box Delivery, Fasting/Satvik meals, and UMS request steps, along with the official Mess Services circular poster.
- **Offline PWA Support**: Cached locally with a custom Service Worker (`sw.js`) so students can open the schedule from their home screen without internet access.

## Tech Stack

- HTML5, CSS3, Vanilla JavaScript
- Progressive Web App (`manifest.json`, `sw.js`)
- Cloud Firestore (batched session analytics)
- Vercel (static hosting)
