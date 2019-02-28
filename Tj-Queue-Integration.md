# Tj Queue 

## Background 
Currently, many of our extension sends notifications instantly which could creates a problem while processing bulk notifications. Also, there is no log to identify whether notification is processed. 

Each Extension should handle bulk activity and maintain logs of each activity.

## Solution
This extension will provide facility to queue data and process queue as per priority.
Data will be deleted from queue once its executed successfully and log will be stored log file.

![Job Queue](https://docs.google.com/drawings/d/1kk1bV2iNw3iN4p6FqZf_yCP2R0er51tmIOZ3s21jYbc/edit)

We have different use cases where we need to queue.
Each provider will have separate cron url with provider name in url.
E.g 
1. Tj notification email
2. Jmail alert
3. JTicketing email

# Implementation Details
---
* [Produce Message](#produce-message)
* [Consume Message](#consume-message)

## Produce Message
* [Message](#message)
* [Property](#property)
* [Delay](#delay)
* [Expiration (TTL)](#expiration-ttl)
* [Priority](#priority)
* [Timestamp, Content type, Message id](#timestamp-content-type-message-id)

### Message
A message data. 
e.g ['foo', 'bar'] or {foo:"Something"} or Hello world etc. 

```php
<?php
use Media\TJQueue\TJQueueProduce;
jimport('tjqueue.tjqueueproduce', JPATH_SITE . '/media');

// Create object of message produce class
$TJQueueProduce = new TJQueueProduce;

// Set message body - This can be any data
$messageBody = "This is message"
$TJQueueProduce->message->setBody($messageBody);

// Push the message to queue
$TJQueueProduce->produce();
```
### Property
```php
<?php
use Media\TJQueue\TJQueueProduce;
jimport('tjqueue.tjqueueproduce', JPATH_SITE . '/media');

// Create object of message produce class
$TJQueueProduce = new TJQueueProduce;

$TJQueueProduce->message->setProperty('client', 'pluginName.consumeClassFileName');

// Push the message to queue
$TJQueueProduce->produce();
```

### Delay 
Message sent with a delay set is processed after the delay time exceed.
Some brokers may not support it from scratch. 

```php
<?php
use Media\TJQueue\TJQueueProduce;
jimport('tjqueue.tjqueueproduce', JPATH_SITE . '/media');

// Create object of message produce class
$TJQueueProduce = new TJQueueProduce;
$TJQueueProduce->message->setDelay(60); // seconds

// Push the message to queue
$TJQueueProduce->produce();
```

### Expiration (TTL)

The message may have an expiration or TTL (time to live). 
The message is removed from the queue if the expiration exceeded but the message has not been consumed.
For example it make sense to send a forgot password email within first few minutes, nobody needs it in an hour.

```php
<?php
use Media\TJQueue\TJQueueProduce;
jimport('tjqueue.tjqueueproduce', JPATH_SITE . '/media');

// Create object of message produce class
$TJQueueProduce = new TJQueueProduce;
$TJQueueProduce->message->setExpire(60); // seconds

// Push the message to queue
$TJQueueProduce->produce();
```

### Priority 

You can set a priority If you want a message to be processed quicker than other messages in the queue.
Client defines five priority constants:

* `messagePriority::VERY_LOW`
* `messagePriority::LOW`
* `messagePriority::NORMAL` (**default**)
* `messagePriority::HIGH`
* `messagePriority::VERY_HIGH`

```php
<?php
use Media\TJQueue\TJQueueProduce;
jimport('tjqueue.tjqueueproduce', JPATH_SITE . '/media');

// Create object of message produce class
$TJQueueProduce = new TJQueueProduce;
$TJQueueProduce->message->setMessagePriority('NORMAL'); 

// Push the message to queue
$TJQueueProduce->produce();
```

### Timestamp, Content type, Message id

Those are self describing things. 
Usually they are set by Client so you don't have to worry about them. 
If you do not like what Client set you can always set custom values:
 
```php
<?php
use Media\TJQueue\TJQueueProduce;
jimport('tjqueue.tjqueueproduce', JPATH_SITE . '/media');

// Create object of message produce class
$TJQueueProduce = new TJQueueProduce;

$TJQueueProduce->message->setCustomMessageId('aCustomMessageId'); 
$TJQueueProduce->message->setTimestamp(time()); 
$TJQueueProduce->message->setContentType('text/plain'); 

// Push the message to queue
$TJQueueProduce->produce();
```

## Consume Message
Consume will dequeue the message and send it to consumer. 
- [Cron setup](cron-setup)
- [Consumer Implementation](xonsumer-implementation)

### Cron Setup
TJQueue comes with default Joomla cli script which dequeue the message and send the to consume class. It derive the consume class name from client which set in message property. 
E.g property value set to 'core.email'
Here 'core' is name of plugin group of tjqueue and email file name which is loaded inside plugins/{pluginName}/consumers/email.php

### Consumer implementation


