# Otus Analytics tag template for Google Tag Manager

A Google Tag Manager web tag template for [Otus Analytics](https://otusanalytics.com), privacy-friendly analytics processed in Europe. Use it to track page views, events, e-commerce and logged-in users, either cookieless or with full tracking.

Full instructions are in the [Google Tag Manager guide](https://docs.otusanalytics.com/integrations/google-tag-manager).

## Tag types

Choose a **Tag type** in each tag you create:

- **Config** loads Otus Analytics and sends page views. Use one per container, with your site ID and tracking mode. You also choose the consent source here: Google Consent Mode, banner variables, no consent banner or consent not required.
- **Event** sends a standard, custom or e-commerce event. You can add event parameters, and e-commerce data can come from the data layer or a variable.
- **User** sets the user ID and user properties for logged-in visitors, or clears them on logout with **Reset**. It works in full tracking mode only, for visitors who accept analytics.

## Import the template

1. Download [`template.tpl`](template.tpl) from this repository.
2. In Google Tag Manager, open your web container and go to **Templates**.
3. Under **Tag Templates**, click **New**.
4. Open the menu with the three dots, choose **Import** and select `template.tpl`.
5. Click **Save**.

## Get started

1. Create a new tag and choose **Otus Analytics** as its type.
2. Keep the **Config** tag type and enter your site ID, found under Site settings in Otus.
3. Select the tracking mode that matches your Site settings, and check the consent source under **Consent**.
4. Use the **Initialization - All Pages** trigger. With banner variables, also fire the tag on your banner's consent event.
5. Test the tag in Preview mode, then publish your container.

## Licence

Released under the [Apache License 2.0](LICENSE).
