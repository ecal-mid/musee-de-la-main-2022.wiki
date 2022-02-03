# MediaPipeClient
Client to retrieve [mediapipe pose](https://google.github.io/mediapipe/solutions/pose.html)
```html
<script src="https://mediapipe.ecal-mid.ch/scripts/mediapipe-client.js" type="module"></script>
```
```javascript
const mediaPipe = new MediaPipeClient()
```
### setup event
Called when mediapipe & webcam are loaded
```javascript
mediaPipe.addEventListener('setup', () => {
  console.log(mediaPipe.video)
})
```
### pose event
Called when mediapipe analysed a frame

Returns an `event.data` containing:
- `skeleton` Smoothed skeleton with mediapipe keypoints
- `skeletonNormalized` Smoothed skeleton with mediapipe normalized keypoints
- `raw` Original mediapipe results

```javascript
mediaPipe.addEventListener('pose', (event) => {
  console.log(event.data) // {skeleton, skeletonNormalized, raw}

})
```
Skeleton schema
```javascript

Landmark as { x: 0, y: 0, z: 0, visibility: 0 }
MEDIA_PIPE_BODY_PARTS = {
  NOSE: Landmark,
  LEFT_EYE_INNER: Landmark,
  LEFT_EYE: Landmark,
  LEFT_EYE_OUTER: Landmark,
  RIGHT_EYE_INNER: Landmark,
  RIGHT_EYE: Landmark,
  RIGHT_EYE_OUTER: Landmark,
  LEFT_EAR: Landmark,
  RIGHT_EAR: Landmark,
  LEFT_RIGHT: Landmark,
  RIGHT_LEFT: Landmark,
  LEFT_SHOULDER: Landmark,
  RIGHT_SHOULDER: Landmark,
  LEFT_ELBOW: Landmark,
  RIGHT_ELBOW: Landmark,
  LEFT_WRIST: Landmark,
  RIGHT_WRIST: Landmark,
  LEFT_PINKY: Landmark,
  RIGHT_PINKY: Landmark,
  LEFT_INDEX: Landmark,
  RIGHT_INDEX: Landmark,
  LEFT_THUMB: Landmark,
  RIGHT_THUMB: Landmark,
  LEFT_HIP: Landmark,
  RIGHT_HIP: Landmark,
  LEFT_KNEE: Landmark,
  RIGHT_KNEE: Landmark,
  LEFT_ANKLE: Landmark,
  RIGHT_ANKLE: Landmark,
  LEFT_HEEL: Landmark,
  RIGHT_HEEL: Landmark,
  LEFT_FOOT_INDEX: Landmark,
  RIGHT_FOOT_INDEX: Landmark
}
```