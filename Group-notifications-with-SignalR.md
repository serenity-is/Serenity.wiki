## Overview
Hello everyone,
today I will (try to) explain a very basic implementation of a notification system based on [SignalR](http://www.asp.net/signalr).
I used the Serenity template to implement a ticketing environment (kind of) and obviously I had the necessity to notify the users when a ticket is created/updated/resolved and so on.
Every ticket belongs to a specific support group and therefore the notifications should be sent only to such group.
I'm trying to contextualize my specific implementation only to give you a better understanding, but it can be obviously adjusted to your needs.

Before starting, remember that I'm not (and do not pretend to be) a MVC/C# evangelist, but I decided to share part of my work with the community in order to thank and help Volkan Ceylan for the kind and precious support the he gave me in the last two month.
For all these reasons, I am obviuosly open to suggestions and (constructive) criticism.

## Hub
The Hub class is the core of SignalR: just to know, every client that connects to your application will be "registered" in the Hub.

So here is my implementation of the Hub:

    using myApp.Administration.Entities;
    using log4net;
    using Microsoft.AspNet.SignalR;
    using Serenity;
    using Serenity.Data;
    using System.Collections.Generic;
    using System.Threading.Tasks;

    namespace myApp.Notification.Hubs
    {
        public class NotificationHub : Hub
        {
            static readonly ILog log = LogManager.GetLogger(System.Reflection.MethodBase.GetCurrentMethod().DeclaringType);
            public override Task OnConnected()
            {
                if (Authorization.IsLoggedIn)
                {
                    log.Debug("User [" + Authorization.Username + "] has connected to the notification hub.");
                    var fieldsUserSupportGroup = UserRow.Fields;

                    List<UserSupportGroupRow> userSupportGroups = null;
                    using (var connection = SqlConnections.NewFor<UserSupportGroupRow>())
                    {
                        // retrieve the support groups to which the user belongs
                        userSupportGroups = connection.List<UserSupportGroupRow>(new Criteria(fieldsUserSupportGroup.UserId) == Authorization.UserDefinition.Id);
                    }
                    foreach (var userSupportGroup in userSupportGroups)
                    {
                        Groups.Add(Context.ConnectionId, userSupportGroup.SupportGroupId.ToString());
                    }
                }
                return base.OnConnected();
            }
        }
    }


So basically we are overriding the OnConnected() method in order to collect the informations about the connected users and their groups membership.
For each support group we create a new group and we add the reference of the client connection (Context.ConnectionId) to such group.
We don't have to worry about duplicate connections/groups not even to remove the disconnected users because these things are already handled by SignalR.
Note that although the standard behaviour of SignalR prevent duplicate notifications to the same user because at a given time a user can only have one and only one ConnectionId, this is not true if the user access your application from different client (or even just different browser), but in that case SignalR will send the notification(s) to every "client" which is exactly what we want to achieve.

## TBD