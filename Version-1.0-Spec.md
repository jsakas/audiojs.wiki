# Version 1.0 Spec

## Functionality Requirements

- Initializing a WebAudio object creates an empty queue.
- Queue items are Track() objects and are added using the addQueue() method
- WebAudio.addQueue accepts a JSON object containing information about the track to be added. It accepts the following key value pairs
 - location (string) - a URL
 - media - an Audio element
 - title (string) - the displayable title
- A WebAudio object has a retrievable variable `WebAudio.playing` which returns a boolean value.
- A WebAudio object fires custom events as it moves through the queue. 
 - 

