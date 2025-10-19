# eventbrite-watcher
A python repo that watches a provided eventbrite event page for html changes

The script should do the following
1. Ask the user to provide an eventbrite url (that will be the event details page)
2. Ask the user to provide a mobile phone number
3. Download the html from the page
4. Set up a polling interval that will change randomly every time (1-3 minutes)
5. Poll the page on the set interval for ANY html changes
6. If an HTML change has been detected send a text message, the text message should read "The page has been updated! Click here to sign up for the event - [LINK]"
