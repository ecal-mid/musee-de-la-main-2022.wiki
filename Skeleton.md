# Skeleton
```diff
- Not compatible with a webgl canvas (Pixi, three, ...)
```
Utilitary class to show keypoints
```html
<script src="https://mediapipe.ecal-mid.ch/scripts/skeleton.js" type="module"></script>
```
```javascript
const skeleton = new Skeleton()
```
### .update(MediapipeSkeleton)
Update with the last skeleton results from MediaPipeClient
```javascript
mediaPipe.addEventListener('pose', (event) => {
  skeleton.update(event.data.skeleton)
  // skeleton.update(event.data.skeletonNormalized)
})
```
### .show(HTMLCanvasContext, \[options\])
Display the skeleton on a specified HTMLCanvas context
```javascript
skeleton.show(ctx, {color: 'red'}) // optionally set the color
```