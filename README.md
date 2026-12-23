# orders-preview: put it on your phones as an app

These files make orders-preview installable on iPhone and Android, with its own icon, working with no internet.

Putting the files online is only how your phone downloads the app once.
Your catalogue, photos and prices are saved **only on your phone**, never online.
Anyone who opens the address gets an empty app with nothing of yours in it.

## Step 1: put the files on Vercel (free, once)
1. On github.com, create a new repository called `orders-preview` (Private is fine).
2. Tap "uploading an existing file" and upload **all** the files in this folder:
   index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png, icon-maskable.png, apple-touch-icon.png
3. On vercel.com, tap Add New → Project, import `orders-preview`, and tap Deploy.
4. You get an address like `orders-preview.vercel.app`.

## Step 2: install on iPhone
1. Open the address in **Safari** (it must be Safari).
2. Tap Share (the square with an arrow) → **Add to Home Screen** → Add.
3. Open orders-preview from your Home Screen from now on, not from Safari.

## Step 3: install on Android
1. Open the address in **Chrome**.
2. Tap ⋮ → **Install app** (or Add to Home screen) → Install.
3. Open it from your home screen from now on.

## Good to know
- After the first open, it works with no internet.
- Each phone keeps its own catalogue. To move your work, use Settings & clear → Save backup file,
  send it to yourself on WhatsApp ("Message yourself"), then Open backup file on the other phone.
- Save a backup now and then. If you delete the app from your Home Screen, its saved work goes with it.
- To update the app later, upload the new index.html to the same GitHub repository. Your phone gets it the next time
  it opens with internet; your catalogue stays.
