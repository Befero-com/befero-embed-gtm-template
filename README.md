# Befero – Video Embeds, Popups & Web Push

Install Befero on your website from a Google Tag Manager web container. Publish video and story embeds, popups, slide-ins, and announcement bars from Befero. The same tag enables configured web push subscription prompts.

## Install

1. [Download the template](https://raw.githubusercontent.com/Befero-com/befero-embed-gtm-template/main/template.tpl). In your GTM web container, go to **Templates → Tag Templates → New**, open the menu, and choose **Import**.
2. Create a tag with **Befero – Video Embeds, Popups & Web Push**.
3. In Befero, go to **Installation** for your website and paste its **Website ID** into the tag.
4. Trigger the tag on **All Pages**. Use only one main-script installation per page.
5. Check the tag and your published widgets in GTM Preview before publishing the container.

Configure web push delivery and allow the website domain in Befero. Direct website push requires the Befero service worker on your website. Hosted push uses the Befero subscription page.

Use the [separate Befero CMP tag](https://github.com/Befero-com/befero-gtm-template) to install a cookie consent banner and Google Consent Mode v2.

[Befero](https://befero.com/) · [Report an issue](https://github.com/Befero-com/befero-embed-gtm-template/issues)
