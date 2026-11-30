# Drishti Shrivastava: portfolio

A one-page portfolio with a "Smile to enter" camera entrance. It's plain HTML, CSS and JavaScript in one file (`index.html`), with no build step.

```
index.html                     the whole site
model/                         your TensorFlow.js model goes here (optional)
certificates/                  certificate images shown in the viewer
Drishti_Shrivastava_Resume.pdf add this yourself
```

## 1. Add your resume

Save your resume as `Drishti_Shrivastava_Resume.pdf` in the same folder as `index.html`. The site links to it in four places.

## 2. Try it on your computer

The browser only allows the camera on HTTPS sites or on `localhost`, so open the site through a local server instead of double-clicking the file:

```
cd portfolio
python -m http.server 8000
```

Then open http://localhost:8000 and choose **Turn on camera**. The first load downloads the face tracker (about 4 MB), so give it a few seconds.

## 3. Put it online (free)

**Vercel** (recommended)
1. Push this folder to a new GitHub repository, for example `DrishtiSh/portfolio`.
2. Sign in at vercel.com with GitHub, choose **Add New → Project**, pick the repository and click **Deploy**. No settings are needed.
3. You get a link like `portfolio-drishti.vercel.app`. To use your own domain (for example `drishti.dev`), add it under **Settings → Domains**.

**Netlify** also works: drag the folder onto app.netlify.com/drop.

Both give you HTTPS automatically, which the camera needs.

## 4. Your CNN

Your model is already in `model/`: `emotion_resnet_final.keras` from `Desktop/merged_dataset/models`, converted to a TensorFlow.js graph model with float16 weights (2.6 MB, down from 15.7 MB). Its browser predictions match the Keras model to within 0.0002.

The settings in `index.html` match how it was trained:

```js
const CNN = { url: 'model/model.json', size: 48, grayscale: true, scale: 1 / 255,
  labels: ['angry', 'disgust', 'fear', 'happy', 'neutral', 'sad', 'surprise'] };
```

To swap in a different model later, export it the same way (`model.export('saved_model')` in Keras, then `tensorflowjs_converter --input_format=tf_saved_model --output_format=tfjs_graph_model '--quantize_float16=*' saved_model model/`) and keep `labels` in the order of your `class_indices.json`.

## 5. Certificates

Certificate images live in `certificates/` as compressed JPEGs. Each entry in the `CERTS` list can have `img` (the file name without `.jpg`) and `verify` (the link from the certificate's QR code); cards with an image get **View certificate** and **Verify** buttons, and the viewer lets visitors flip through all of them. Internship certificates are listed in `DOCS` and opened from the Experience cards.

Every certificate in the list now has an image; only the HackWave banner has none. To add one, drop a JPEG into `certificates/` and add `img` (and `verify`, if it has a QR code) to its entry.

## 6. Things to edit

- **Project links:** the admin dashboard, solar system and Simon game cards link to their live demos and repositories. The AI interview platform has no links yet: add a `<div class="plinks">` like the other cards once its repository is public. Cards are filtered by their `data-cat` value (`ai`, `web`, `iot`); update the counts on the filter buttons if you add or remove a card.
- **Certificates** come from the `CERTS` list at the top of the first `<script>`. Add, remove or reorder entries there; the slider and filter counts read from it (update the numbers on the filter buttons if you change how many there are).
- **CGPA and school marks** are in the Education cards. Update or remove them as you prefer.
- **Skills strip**: edit the two `<ul class="mq">` lists in the Toolkit section. Items with `class="a"` are highlighted.
- **Greetings and where they lead** are in the `OUT` object in the script.

## How it works

1. The camera starts only after the visitor clicks, and it streams to the page, never to a server.
2. MediaPipe Face Landmarker (loaded from jsDelivr, model from Google's storage) finds 478 face points, about ten times a second.
3. Your CNN classifies a crop of the face. If it isn't present, blendshape scores are used.
4. Scores are averaged. Holding a smile for about a second fills the ring and opens the site. After about six seconds, any other expression picks a starting point instead: surprised goes to Projects, neutral to Experience, and sad or frowning opens the 30-second view.
5. The camera turns off as soon as the expression is decided.

If the camera is blocked, missing or the visitor skips, the site works exactly the same without it.
