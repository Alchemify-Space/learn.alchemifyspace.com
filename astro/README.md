# Astro Seekho

Roman Urdu mein Astro seekhne ki website. Is ke sabaq LumoLifts project ki misaalein istemal karte hain; yeh LumoLifts ki public website ka hissa nahi hai.

Node.js 24 install karke is folder mein:

```sh
npm install
npm run dev
```

Terminal mein diya gaya local address browser mein kholein, aur `/astro/` par jaayein. Server sirf isi computer ke `127.0.0.1` address par chalta hai; band karne ke liye `Ctrl + C` dabayein.

## Publish karna

Source mein tabdeeli ke baad is folder mein `npm run build` chalayein. Yeh `/astro/` ke liye website banata hai aur generated `index.html` aur `_astro/` assets isi folder mein copy karta hai. Source aur generated files ko commit karke `main` par push karein; GitHub Pages repository ke root se site publish karta hai. `dist/` aur `node_modules/` commit nahi hote.
