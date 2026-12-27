INNER CITY COMMUNITY FOUNDATION WEBSITE PACKAGE

This ZIP contains the first website draft for Azure App Service.

IMPORTANT BEFORE PUBLIC LAUNCH
1. Replace the circular YOUR LOGO placeholders with the foundation's original logo.
   The logo can be added as assets/logo.png and the page updated to display it.
2. Confirm the public contact phone number and add an official email/address if desired.
3. Review all wording and add verified project photographs and project details.
4. No online donations or payment processing are enabled in this first draft.

PACKAGE CONTENTS
- index.html: website content
- assets/styles.css: responsive design and colours
- server.js and package.json: simple Node.js web server
- web.config: default document settings for Windows App Service

AZURE NOTE
Before deployment, check whether the App Service is Windows or Linux and which runtime/stack is configured. For a Linux App Service, use a supported Node.js runtime and the start command `npm start`. Do not change App Service settings until the configuration has been checked.
