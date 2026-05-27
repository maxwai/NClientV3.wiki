# Problem loading main page when starting app

## Symptoms

- App starts but no galleries are loaded
- On the bottom of the screen, a pop up with the option to "try again" shows up

## Steps to fix

### Check if website loads

In your normal browser, check if the websites loads and you are able to clear the Captcha. If not, this is a problem with the website or your phone and/or internet connection. In that case don't create a bug report here but try to fix this first and then see if the app loads.

If you can't make the website load and you are sure that the website loads for others, you may open a discussion in the [Discussions](https://github.com/maxwai/NClientV3/discussions) Tab.

### Force close

In the Android App settings, force close the app, this will reset the cookies and may help

### Disconnect VPN or add API Key

It may be that you are running into rate limits with the API. This may be because you are using a VPN or just because the app is doing a lot of request.

The easiest way to temporarily fix this is by disconnecting from the VPN and see if it works.

If a VPN connection is a must, then adding an API key in the Settings will help with the rate limits.