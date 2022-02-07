# Examples
1. **download boilerplates** ([folder](https://github.com/ecal-mid/musee-de-la-main-2022/tree/main/static/boilerplates), [download](https://minhaskamal.github.io/DownGit/#/home?url=https://github.com/ecal-mid/musee-de-la-main-2022/tree/0cbb9a5d8a2afb75fb59a802621c10c502043224/static/boilerplates))
3. Run these folders with a http server / live server
4. Go to your localhost (with the proper port) [localhost:5500/boilerplates](http://localhost:5500/boilerplates/)

---
# Documentation
Find it at the repo @ecal-mid/mediapipe

# CDN
### Scripts
- Skeleton - [skeleton.js](https://mediapipe.ecal-mid.ch/scripts/skeleton.js) ([doc](../wiki/Skeleton))
- MediaPipeClient - [mediapipe-client.js](https://mediapipe.ecal-mid.ch/scripts/mediapipe-client.js) ([doc](../wiki/MediaPipeClient))
- MediaPipeSmoothPose - [mediapipe-smooth-pose.js](https://mediapipe.ecal-mid.ch/scripts/mediapipe-smooth-pose.js) ([doc](../wiki/MediaPipeSmoothPose))
- MediaPipePlayer (+ Recorder) - [mediapipe-player.js](https://mediapipe.ecal-mid.ch/scripts/mediapipe-smooth-pose.js) ([doc](../wiki/MediapipePlayer))

### CSS
- [reset.css](https://mediapipe.ecal-mid.ch/styles/reset.css)
- [main.css](https://mediapipe.ecal-mid.ch/styles/main.css)

---
# HTML example
```html
<link rel="stylesheet" href="https://mediapipe.ecal-mid.ch/styles/reset.css">
<link rel="stylesheet" href="https://mediapipe.ecal-mid.ch/styles/main.css">
<script src="https://mediapipe.ecal-mid.ch/scripts/mediapipe-client.js" type="module"></script>
<script src="https://mediapipe.ecal-mid.ch/scripts/skeleton.js" type="module"></script>

<!-- your main script here, make sure to put defer on it -->
<script src="./js/main.js" defer></script>
```
If you use `import` modules, check out the [boilerplates](#Examples).
