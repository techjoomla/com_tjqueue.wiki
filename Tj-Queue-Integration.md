# Tj Queue 

## Background 
Currently, many of our extension sends notifications instantly which could create a problem while processing bulk notifications. Also, there is no log to identify whether the notification is processed. 

Each Extension should handle bulk activity and maintain logs of each activity.

## Solution
This extension will provide facility to queue data and process queue as per priority.
Data will be deleted from the queue once it's executed successfully and the log will be stored log file.
![Job Queue](https://user-images.githubusercontent.com/15344223/54255141-d565f180-457c-11e9-88f5-e0ea440ac786.png)
We have different use cases where we need to queue.
Each provider will have separate cron URL with the provider name in URL.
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
For example, it makes sense to send a forgot password email within the first few minutes, nobody needs it in an hour.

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
Usually, they are set by Client so you don't have to worry about them. 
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
* [Write consumer class](#Writing-consumer-class)
* [Message Properties](#message-properties)
* [Cron setup](#cron-setup)

### Writing consumer class
TjQueue dequeues the message and sends it to consume class, So now it's up to the consumer class to how to consume the message. 
TjQueue derive the consumer class name and class file path from **client** value. Let's see an example 
**E.g** client = core.email. 
TjQueue explode's the **client** by dot(.) operator. So here
* Plugin name:- **core** 
* File name:- **email.php**
* Class name (E.g Tjqueue**CoreEmail**)
* File path: /plugins/tjqueue/{PLUGIN_NAME}/consumers/{CONSUMER_NAME}.php.
  **E.g** /plugins/tjqueue/**core**/consumers/**email.php**
* This class file should have method **consume**

Refer the following code to implement message consumer class
```php
<?php
// No direct access
defined('_JEXEC') or die;

class TjQueuePluginNameConsumerName  // E.g TjqueueCoreEmail  
{
	/**
	 * Method the consume the Message
	 *
	 * @param   string  $message  A Message
	 *
	 * @return  boolean  This method should return acknowledgement flag, If 'true' then it will assume message is consumed successfully and it can be removed from queue. If 'false' then message consumption failed and needs to reprocess.
	 *
	 * @since 0.0.1
	 */
	public function consume($message)
	{
	    $messageBody = $message->getBody();
		/*
		 * Consume message code goes here.
		 */
	
	    // Send acknowledgment flag based to consumption success/failed
            return true/false;
       }
}
```
### Message Properties
Message object have getter's method to read the properties that set while crafting the message.
* Body
* Timestamp
* Content type
* Custom Message id
* Property
* Properties
```php
<?php
$messageBody      = $message->getBody();
$aCustomMessageId = $message->getCustomMessageId(); 
$timestamp        = $message->getTimestamp(); 
$contentType      = $message->getContentType(); 
$property         = $message->getProperty('propertyName'); 
?>
```


### Cron Setup
TjQueue comes with Joomla CLI script which dequeues the message and sends it to the consumer class.
```php
php JOOMLA_SITE/cli/tjqueue.php -t TOPIC_NAME -n MESSAGES_LIMIT

OR

php JOOMLA_SITE/cli/tjqueue.php --topic="TOPIC_NAME" --n="MESSAGES_LIMIT"
```
#### Cron parameters
 * TOPIC_NAME: Name of the topic from which messages to read. 
   In case of *AWS SQS* this is the queue name.
* MESSAGES_LIMIT (optional): Number of Messages to read from the queue(Default 50).