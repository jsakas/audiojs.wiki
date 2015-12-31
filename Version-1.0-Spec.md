# Version 1.0 Spec

## Functionality Requirements

- Initializing a WebAudio object creates an empty queue.
- Queue items are Track() objects and are added using the addQueue() method
- WebAudio.addQueue accepts a JSON object containing information about the track to be added. It accepts the following key value pairs
 - location (string) - a URL
 - media - an Audio element
 - title (string) - the displayable title
 - element (HTML element) - an HTML element that visually represents the track. 
 - play_button (HTML element) - an HTML element that is to be used as a play/pause button. Depending on the state of the track, the functionality of this button changes from playing or pausing the audio. 
- A WebAudio object has a retrievable variable `WebAudio.playing` which returns a boolean value.
- A WebAudio object fires custom events as it moves through the queue that the programmer can use to trigger UI updates
- There must be some way to easily visualize a queue, but AudioJS does not enforce any rules about your HTML structure.
 - if an `element` key/value pair is present when a track is added to the queue, this element gets updated with class 

