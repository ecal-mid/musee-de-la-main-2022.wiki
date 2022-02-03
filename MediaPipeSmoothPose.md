# MediaPipeSmoothPose
Skeleton Smoothing
```html
<script src="https://mediapipe.ecal-mid.ch/scripts/mediapipe-smooth-pose.js" type="module"></script>
```
```javascript
const smoother = new MediapipeSmoothPose()
// or with parameters
const smoother = new MediapipeSmoothPose({
  lerpAmount: 0.33, // range [0-1], 0 is slowest, used by lerp()
  dampAmount: 0.1, // range ~1-10 [0 is fastest], used by smoothDamp()
  dampMaxSpeed: Infinity // max speed, used by smoothDamp()
})
```
### .target(MediapipeSkeleton)
Update with the last skeleton results from MediaPipeClient
```javascript
mediaPipe.addEventListener('pose', (event) => {
  smoother.target(event.data.skeleton)
  // smoother.target(event.data.skeletonNormalized)
})
```
## Retrieve smoothing
Use it on your draw loop.
### .smoothDamp()
```diff
+ Recommended over .lerp()
```
```javascript
// updates and returns lerped MediapipeSkeleton or undefined (if nobody is here)
const pose = smoother.smoothDamp()

yourSkeleton.update(pose)
```
### .lerp()
```javascript
// updates and returns smoothened MediapipeSkeleton or undefined (if nobody is here)
const pose = smoother.lerp()

yourSkeleton.update(pose)
```