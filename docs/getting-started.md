# Getting started

## Overview
This demo app provides:
- A basic Incident entity and CRUD screens
- A REST integration that fetches a suggested resolution and stores it on the Incident

## Prerequisites
- Access to an OutSystems environment (Personal Environment or Platform Server)
- Permission to import and publish an application
- Internet access (the REST call uses a public API)

## Import and publish
1. Download `outsystems/OutSystemsMiniLab.oap`
2. In Service Center:
   - Go to **Factory → Solutions**
   - Select **Upload & Publish a Solution**
3. Upload the `.oap` file and follow the publish steps

## Run the app
1. Open the application from your environment’s Applications list
2. Go to the **Incidents** screen
3. Create a new Incident (example):
   - Title: “Login fails on iOS”
   - Severity: High
   - Status: Open
4. Save

## Test the REST integration
1. Open an Incident detail/edit screen
2. Click **Get Suggested Resolution**
3. The app calls:
   - `GET https://api.adviceslip.com/advice`
4. The returned `slip.advice` value is saved into **SuggestedResolution**
5. Refresh the page to confirm it persisted

## Where to look next
If something doesn’t work:
- Confirm the app is published
- Confirm your environment can reach external URLs
- See troubleshooting → `pitfalls-and-debugging.md`
