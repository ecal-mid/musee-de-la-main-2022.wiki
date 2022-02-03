# Player
Record and playback Mediapipe poses
```html
<script src="https://mediapipe.ecal-mid.ch/scripts/mediapipe-player.js" type="module"></script>
```
```javascript
let recorder = new MediaPipePlayer()
```
### .update(MediapipeSkeleton)
Update with the last skeleton results from MediaPipeClient
```javascript
mediaPipe.addEventListener('pose', (event) => {
  recorder.update(event.data.skeleton)
})
```
### .is(state)
Returns true is passed state matches current state of recorder.
- state: `"idle"`, `"playing"`, `"recording"`
```javascript
if (recorder.is('playing')) return
```
### .startPlayback(\[options\])
### .stopPlayback()
Will trigger the event playbackpose on eache poses
**Options:**
- loop: `Boolean` make it loop
```javascript
recorder.startPlayback({ loop: false })
recorder.stopPlayback()
```
### .startRecord(\[options\])
### .stopRecord()
```javascript
recorder.startPlayback()
// or
recorder.startPlayback({
  skipFrames: 10, // will save 1 frame every 10 frames, file will be lighter
  bufferMaxDuration: 10 * 1000, // milliseconds, recording will be of 10s max, then rewrites on its frames
})
recorder.stopPlayback()
```
### .getRecording()
### .setRecording(jsonData)
Get and set compressed record data.
```javascript
const jsonData = recorder.getRecording()
recorder.setRecording(jsonData)
```
### Events
```javascript
recorder.addEventListener('playbackpose', (event) => {
    // console.log(event.data.recordedSkeleton)
})
recorder.addEventListener('playbackstop', () => { // doesn't trigger if playback is looping
    // only triggers if playback not looping
})
```
