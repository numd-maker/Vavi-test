# 🌃 Neon Highway (네온 하이웨이)

Steer a yellow car between lanes, dodge traffic and save a charged boost for a tight spot.

[Play on Netlify](https://test-0826.netlify.app/) — Some Korean labels may appear garbled in the hosted version. The preview below uses the original Korean encoding.

<img src="docs/screenshots/app.png" width="860" alt="A live run on the neon highway with the score, shield indicator and boost meter visible.">

*A live run on the neon highway with the score, shield indicator and boost meter visible.*

## ✨ Features

* Move between lanes with the keyboard or touch controls.
* Watch the shield count and charge the boost. During a boost, collisions clear other cars and earn points.
* Drag to rotate the camera and switch the engine sound on or off.

## 🛠️ Built With

JavaScript, Three.js, WebGL and the Web Audio API.

## How it works

The road markings and traffic move past the player’s car. Overlapping 3D bounds trigger different outcomes depending on whether boost is active. This lets one collision test handle both damage and bonus points.

## Try it

Press **Drive**. Use **↑** and **↓** or **W** and **S** to switch lanes. Press **Space** when the boost meter is full.

The source uses Korean CP949 encoding despite its UTF-8 declaration. Some symbols are literal question marks in the original file.

## Run locally

From the repository folder, run this command with Python 3 to create a UTF-8 preview. The original file stays unchanged.

```sh
python -c "from pathlib import Path; Path('preview.html').write_text(Path('index.html').read_text(encoding='cp949'), encoding='utf-8')"
```

Open `preview.html` in a WebGL-capable browser with internet access to load Three.js.
