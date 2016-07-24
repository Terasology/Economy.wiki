# Economy Wiki

I'll try to extend this wiki and provide an easy walkthrough/tutorial in the future.
For now, you can find some basic guidelines here.

There are currently two ways you can use this mod:  
**1. Create resource production and consumer entities.**  
**2. Make your custom storage component compatible with other storage/logistic systems.**

## 1. Creating resource producers/consumers
That one is easy: Just add a [MarketSubscriberComponent](https://github.com/Terasology/Economy/blob/master/src/main/java/org/terasology/economy/components/MarketSubscriberComponent.java) to your entity. 
There you have the possibility to specify what resources are needed to produce the specified productscan be left empty if there are none). You also have to set an entityRefs to the entities where the _MarketLogisticSystem_ should look for storage components, one to draw potential consumption resources from and one to store potential products. You'll also need to specify the time interval (should be in seconds) on which the production and consumption events are sent. Currently you'll also need to register your entity to the _MarketSubscriberComponent_ to the [MarketUpdaterSystem](https://github.com/Terasology/Economy/blob/master/src/main/java/org/terasology/economy/systems/MarketUpdaterSystem.java) by sending a _SubscriberRegistrationEvent_ (uses default constructor).

## 2. Registering custom storage components
The only thing you really have to do is to implement the [StorageComponentHandler](https://github.com/Terasology/Economy/blob/master/src/main/java/org/terasology/economy/StorageComponentHandler.java) for the storage-component you use in your mod. When the handler is ready, you'll need to register it in the [StorageHandlerLibrary](https://github.com/Terasology/Economy/blob/master/src/main/java/org/terasology/economy/systems/StorageHandlerLibrary.java) by calling `storageHandlerLibrary.registerHandler(StorageComponentHandler handler)`.
Then you are already done :). Keep in mind that the handler most likely has to translate the resource representation within the economy module (String type, int amount) into your own, which will most likely be an actual item. I'll try to set up the a standard handler for the core stuff as a good example. For now you can use the very simple [InfiniteStorageHandler](https://github.com/Terasology/Economy/blob/master/src/main/java/org/terasology/economy/InfiniteStorageHandler.java) for the [InfiniteStorageComponent](https://github.com/Terasology/Economy/blob/master/src/main/java/org/terasology/economy/components/InfiniteStorageComponent.java) as a rough guide. 