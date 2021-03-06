Welcome to the 2021-Expendables wiki!

Realtime Notifier uses SignalR to send push notifications to all active Sitecore "**Content Editor**" users to update them about the latest changes that other users might have done. This includes the following operations for processing the push notifications.

* Item Saved
* Item moved to a workflow stage
* Item approved for publishing
* Item rejected for publishing

Currently, it is considering the only item save events for processing but it can be easily extended for other events as well by simply creating a new events and trigger a push notifications.
