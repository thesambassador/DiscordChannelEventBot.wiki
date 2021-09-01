# Quickstart/Summary:
* To create an event, use the syntax "!event Event Title | Event Date and Time | Event Description", such as:

!event Board games at the lab | 9/2 at 5pm | Play board games and get drinks at The Lab! Message me when you get there to find us!

![createvent](https://github.com/thesambassador/DiscordChannelEventBot/blob/master/wikiscreenshots/createEventStrict.gif)

* To edit the event, simply edit your original post (where you put the !event command)

![editevent](https://github.com/thesambassador/DiscordChannelEventBot/blob/master/wikiscreenshots/editEvent.gif)

* To cancel the event, simply delete your original post.

![deleteevent](https://github.com/thesambassador/DiscordChannelEventBot/blob/master/wikiscreenshots/deleteEvent.gif)

* Events are summarized at the bottom of the events channel. Click the event title to go to the event, react to RSVP

# More details

## Viewing and RSVPing to Events
Events are summarized at the bottom of the channel, where you can see events that are happening today, events that are happening later in the week, and the last ~10 events that have been created overall. At the bottom of the summary, you also can click to view the Google Calendar for the server.
![Summary](https://github.com/thesambassador/DiscordChannelEventBot/blob/master/wikiscreenshots/eventsummary.png)

Click on the event title in the summary to jump up to that event and get full details.
![jumptoevent](https://github.com/thesambassador/DiscordChannelEventBot/blob/master/wikiscreenshots/jumpToEventFromSummary.gif)

Click on the green check mark underneath the event to RSVP to the event. Click the question mark to say you might attend.
![rsvp](https://github.com/thesambassador/DiscordChannelEventBot/blob/master/wikiscreenshots/RSVP.gif)

Click the red X to remove yourself from the RSVP/Maybe list if you're no longer able to attend.
![unrsvp](https://github.com/thesambassador/DiscordChannelEventBot/blob/master/wikiscreenshots/unRSVP.gif)

Click the event title on the event to jump to the original message that created the event
![jumptoogevent](https://github.com/thesambassador/DiscordChannelEventBot/blob/master/wikiscreenshots/jumpToOGEvent.gif)

You can view the Google Calendar link for the event by clicking the "Calendar" link.
![calendar](https://github.com/thesambassador/DiscordChannelEventBot/blob/master/wikiscreenshots/calendarLinkOnEvent.png)

If the event creator has created a discussion thread for the event, you'll automatically be added if you RSVP. You'll be able to view the thread and join the discussion then.
![userthread](https://github.com/thesambassador/DiscordChannelEventBot/blob/master/wikiscreenshots/userThreadAccess.png)

## Hosting Events
### Creating the event
To create an event, you use the !event command. You can use a strict syntax of the form "!event Event Title | Event Date and Time | Event Description", or a loose syntax that just contains some text and a time.

!event Board games at the lab | 9/2 at 5pm | Play board games and get drinks at The Lab! Message me when you get there to find us!
or
!event Board games at the lab on 9/2 at 5pm

If you use the loose syntax, you may not get the expected title/description that you want, so it's recommended to use the strict syntax. 

The bot will reply to your post once it's done creating the event. You can click the link it gives you to jump to your event in the Events page.

### Editing the event
To edit the event, simply edit your original post. To easily jump back to your original post, find your event on the Events channel, then click the event title there to jump back to your original post:

Now edit the event, changing whatever details you want. 

### Deleting the event
To delete the event, simply delete your original post. To easily jump back to your original post, find your event on the Events channel, then click the event title there to jump back to your original post:

Now delete the event:

Note that RSVPed users will be messaged that the event is canceled. 

### Creating a discussion thread for the event
You can create a discussion thread for the event by reacting to your event in the events channel with the Keyboard emoji:

![thread](https://github.com/thesambassador/DiscordChannelEventBot/blob/master/wikiscreenshots/createThread.gif)

The thread will automatically add any RSVPed users to it. You can use @here to send a notification to users if you want to remind them or get more details.