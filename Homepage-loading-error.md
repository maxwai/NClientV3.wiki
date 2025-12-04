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

### Change User-Agent

In the Settings inside the App, change the User-Agent to one of the following (**Remember to backup the User-Agent value to be able to put it back after testing if this didn't help**):

- `Mozilla/5.0 (Linux; Android 6.0; Nexus 5 Build/MRA58N)`
- `Mozilla/5.0 (Linux; Android 15; sdk_gphone64_x86_64 Build/AE3A.240806.036; wv) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/131.0.6778.104 Mobile Safari/537.36`