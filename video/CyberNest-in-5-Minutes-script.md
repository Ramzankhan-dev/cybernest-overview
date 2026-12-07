# CyberNest in 5 Minutes

CyberNest | Overview

- Video length: 05:21 (title card 0:00–0:04, closing card at 05:15)
- Narration: 799 words. Each paragraph starts at its timestamp; the captions (.srt / .vtt) follow the narration sentence by sentence.

## What CyberNest is

**[00:04]** CyberNest is an Android Mobile Device Management system. It lets an organization manage its company phones from one place. It has three parts. The Dashboard is a React web app for administrators. The Backend is a Node.js REST API with a PostgreSQL database, and it reaches the phones through Firebase Cloud Messaging. The Agent is an Android app that runs on each company phone as its Device Owner.

**[00:32]** Four roles use it. The Super Admin runs the whole platform. An Organization Admin runs one company. A Department Manager sees a single department. And employees never use the dashboard: they only have the app on their phone.

## Super Admin

**[00:46]** The Super Admin creates organizations and can suspend them. Policy Templates are bundles of apps: assigned to an organization, their apps become locked apps on all of its phones. Critical Security Events gathers failed sign-ins, remote wipes and other serious events from every organization.

## Organization Admin

**[01:05]** From here on we work as Ayesha, the Organization Admin of the demo company Nexora Logistics. Her dashboard has ten summary cards, a fleet overview, security alerts, quick actions, charts, and the latest activity. A phone counts as offline when it has not checked in for ninety seconds.

## Departments and employees

**[01:24]** Departments group the organization's people and phones. Each one can have a default policy and one Department Manager. On the Employees page, Ayesha adds people with a verified email address, gives each one a phone, suspends accounts, and sets the password that employees use in the phone app.

## Device enrollment

**[01:42]** Only company phones can be enrolled. Each one is first registered by its serial number as a pre-approved device. Bulk Enroll then generates a QR code that is bound to that one phone. The app on the phone scans it, the server checks that the hardware matches, and the phone is enrolled.

## Devices

**[02:00]** The Devices page shows each department's phones as cards, online or offline. A phone's details have five tabs: General, Location, Apps, Policy and Commands, with buttons such as Lock, Ring, Enable Kiosk and Wipe.

## Policies

**[02:16]** A policy is a set of rules. Eleven restrictions control features such as the camera, Bluetooth, USB file transfer and screenshots. Mobile data, always on, keeps the phone reachable. There is a password policy, a list of blocked apps, and kiosk mode, which pins the phone to one app, if needed only during working hours. A policy is assigned to one phone or to a whole department. When a phone has several policies, the strictest setting wins.

## Remote commands

**[02:43]** The Command Center sends a command to many phones at once. The server records each command and hands it to Firebase, which delivers it to the phone. The tabs then show it as Pending, Completed, or Failed with the reason.

## Applications

**[02:57]** Applications is the organization's app catalogue. Ayesha uploads company APK files, installs them on departments or single phones without the user doing anything, and blocks an app across the whole organization, which hides it on every phone.

## Device map and geofencing

**[03:13]** The Device Map shows the phones at their last reported position, green online and red offline. Locate Device asks a phone for its position right now. A geofence is a circle around a point: when the phone leaves it, the exit is logged and the admins are notified.

## Compliance, alerts and audit logs

**[03:30]** The Compliance page shows whether every phone is actually following its policies. Alerts lists what needs attention now: offline or rooted phones, compliance problems, and serious events from the audit log. Audit Logs is the full record of who did what, with CSV and PDF export.

## Notifications, live chat and AI assistant

**[03:49]** The bell collects alerts and unread chat messages. The Notification Center sends messages to the phones: to everyone, one department or one device, now or scheduled. Live Chat connects the admin with her managers and with the Super Admin, and the AI Assistant answers questions about using CyberNest.

## Reports

**[04:09]** Reports offers ten ready-made reports, each one downloadable as PDF or Excel, and a Custom Report Builder for your own columns, filters and date range.

## Department Manager

**[04:20]** A Department Manager, like Sana for Field Operations, gets a shorter menu and sees only her own department: its employees, phones, map, commands, compliance and reports. Phones outside her department are refused, and her own phone is managed by the Organization Admin.

## Employee app

**[04:38]** On the phone, the employee scans the QR code, completes the protection setup, and signs in with the Employee ID and password. The Status tab shows the policy and the compliance state. A Lock command shows a full-screen page that only Unlock removes. Kiosk mode pins the phone to one app. And when mobile data is switched off without Wi-Fi, a Mobile Data Required screen stays until data or Wi-Fi is back.

## The full walkthrough

**[05:04]** That is CyberNest in five minutes. The full walkthrough has twenty-three chapters that go through every screen, role by role, and the link is on the next card. Thank you for watching.

