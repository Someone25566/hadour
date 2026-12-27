# حضور Hadour — church attendance register

A register for church service meetings. Servants record who came, the register counts lateness, the absent get a follow-up list, and the week comes out as a printable report.

**Live:** https://7dor.pythonanywhere.com/

## What it does

- **Attendance in one tap.** Each meeting is recorded against the member list, with lateness calculated rather than typed.
- **More than one servant at a time.** Several servants can record the same meeting without overwriting each other.
- **Follow-up list.** Everyone absent, in one list, ready to call.
- **Weekly report.** Export as PDF, Excel, CSV or PowerPoint. In the PDF, absentees are shaded, times print as 12-hour AM/PM exactly as entered, and column headers repeat on every page.
- **Roles.** The weekly report is restricted to the secretary role; members cannot open it.
- **Churches kept apart.** Each church has its own join code and sees only its own data.
- **Access control.** HTTPS enforced, login attempt limits, sign out of all devices, one-click backup download.
- **Android app.** A WebView build of the same site, so updates reach phones without a new install.

## Stack

- **Backend:** Python
- **Database:** SQLite
- **Exports:** PDF, Excel, CSV, PowerPoint generated server-side
- **Hosting:** PythonAnywhere
- **Android:** WebView shell over the live site

## Why the source is not here

This repository is a showcase. The application source is not public. The live site is open to visit.

## Screenshots

Coming to this README.

---

Built by [Youssef Sameh Salah](https://youssefsalah.pythonanywhere.com/) in Cairo.
