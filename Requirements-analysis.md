The following document is an analysis of the code on [last commit](https://github.com/raaaahman/notification-center/commit/af086175c661586f691947886a519f8b550a6f5d) against the version 1 of the [WP Notify requirements document](https://docs.google.com/document/d/1SoIaFqXkXiVzq5mizbZQafMfL36bD0WKj8iwYM823MI/)

## The notification model

![The WPNotify_BaseNotification class is composed of a WPNotify_RecipientCollection class, a WPNotify_BaseMessage class and a WPNotify_BaseSender class](images/notification_class.png)

The notification is implemented as a **composition** of three components:

- A collection of recipients, which will receive the notification
- A message to be displayed
- Information about the sender

### Uses cases application

The composition principle would be key for implementing our uses cases while **keeping code duplication** minimal as we could reuse behaviors from one notification type to another. 

![The different notification types are composed of two variations of recipients collection and messages types.](images/notification_implementations.png)

The example above shows how we could implement the `WPNotify_RecipientCollection` and `WPNotify_Message` interface only twice, and to compose our five uses cases by combining these two **separate behaviors**.

This would also ease the changes if our cases evolve during the project life-cycle.

### Requirements observations

- 5.1.A: Because the `WPNotify_Notification` interface extends both `JsonSerializable` and `WPNotify_JsonUnserializable` interfaces, we have a guarantee that any notification instance could be serialized.
- 5.1.B: The `Recipient` interface is implemented as a `RoleRecipient` and a `UserRecipient`, and a `CapabilityRecipient` could be implemented as well to validate 4.2 - Backend.B.
- 5.1.C: The `status` property is actually tied to the `WPNotify_Notification`. So we either have to duplicate a notification for each of its recipients, or store the status in the recipients instead.
- 5.1.D: This could be done by creating a persistence layer for recipients, but is out of the scope of this code. The sender information could be a factor to select these different notifications, but:
	+ It is [hardcoded](https://github.com/schlessera/notification-center/blob/af086175c661586f691947886a519f8b550a6f5d/includes/Factory.php#L43) in the current state of the code.
	+ It will require plugins and theme authors to play 'by-the-book' and registers their own senders.

## Two levels of API

5.3.A: The [draft for the (unimplemented) API](https://github.com/schlessera/notification-center/blob/master/docs/internal-api.md) defines a very easy to use interface for entry-level programmers:

```php
/**
 * @param int|string|array|WPNotify_Recipient $recipients can be a user ID, a role string, an array of user IDs or role strings, or an instance of an object implementing the WP_Notification_Recipient interface.
 * @param string|WPNotify_Message $message can be string or an instance of an object implementing the WP_Notification_Message interface.
 **/
wp_notify( $recipients, $message )
```

![The procedural API calls to the aggregate notification factory, that allows plugins to register their own notification factories](images/factory_class.png)

5.3.C: My guess is that this function is intended to use a `WPNotify_Factory` behind the scenes, or more precisely, the `WPNotify_AggregateFactory`, that may allow each plugin to registers its own `WPNotify_Factory` to tailor the notification creation to its needs, or just to identify its own notifications.

## Persistence

4.2 Backend C: The [WPNotify_NotificationRepository](https://github.com/schlessera/notification-center/blob/master/includes/persistence/NotificationRepository.php) defines an interface to implement the different persistence mechanism, although it is unclear how it should be plugged to the system at the moment.

## Going Further

5.1.E: Stresses the importance of including a **background queue** to decouple the sending of notification to the processing of frontend requests, although no abstraction for this matter have been drafted so far.

Maybe we should define and include the concept of **channel** like mentioned in 4.2 Backend D, 5.1.D and 5.1.E ?

## August 24, 2020 talk notes:

schlessera:

> In terms of the notification API and implementation the presence (or not) of a Background queue should be transparent and irrelevant. 
> As there are interface at all the major code intersection, a background queue should be easy to interject anywhere needed in the form of a Decorator.
> Note that a background queue is nothing more than a specialized cache, and should not have any direct impact on the business logic.

raaaahman:

>  I see you [schlessera] wrote an interface for the persistence layer (Repository), but I'm failing to get how it connects to the rest of the components.

schlessera:

> The persistence layer should be replaceable, as any really large project will need to get away from an SQL database anyway.
> So, while the default implementation of these interfaces would be using WPDB to store in the SQL database, for example, a more robust implementation could be added on larger sites using a specialized message queue like Redis or similar.
> Keep in mind that these interfaces leave it open for the actual storage to not only be moved in space (on a different server) but also in time (stored for later processing by a different application).

schlessera: 

> So the current architecture is really modeled in such a way that all the business domain concepts are present, but implementation details like persistence and background queues should not appear in that business domain.
> That's why you use interfaces then, so that you can decorate at as many layers as you want, and the system still just uses whatever it receives and it just works.

raaaahman:

> I'm not sure I've guessed your intention correctly behind the AggregateFactory

schlessera:

> The reason why it is an AggregateFactory is so that you can register additional factories (from within plugins) that add completely new types of notifications that the Core implementation doesn't know about, but still needs to be able to instantiate.

aristath:

> I think the code that schlessera wrote is architecturally a great starting point for us to build on. I had my concerns regarding the way it is structured. It felt a bit out of place with the rest of the WP code, but after discussing it in this channel this week, realized that it's the right move. WP should start using a better structure, and the fact that we've been doing things a certain way for a decade doesn't mean we should keep on doing the same things. It feels too good to be in WP, but I guess WP should just get better
> It is complex code, and I admit I had to go back and forth in files in order to understand the data path and implementation, but that's for good reason. It's versatile and will cover all our needs.

schlessera:

> You should keep the following in mind:
> You can solve simple problems properly with a complex solution... but you cannot solve complex problems properly with a simple solution.

schlessera:

> So, as this is a problem that is inherently complex, trying to build a simplistic solution so that the DX is easy is the wrong way and leads to a lot of pain.
> So we need a complex solution to do it properly. But a complex solution does not need to always be used at full complexity.

folletto:

> As a sidenote: we can always provide a simple API, on top of the more structured one. Layers can work super well.