# Рецептурник за малчугани

Vegetarian recipes for children aged 1–3. A static site on GitHub Pages, with a Firebase Realtime Database so visitors can submit recipes.

## 1. Publish on GitHub Pages
1. Create a new **public** repository on GitHub.
2. Upload `index.html` (plus this README and `firebase-rules.json` if you like).
3. Go to **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)` → **Save**.
4. After 1–2 minutes the site is at `https://<username>.github.io/<repo>/`.

## 2. Set the Firebase security rules (required)
1. Firebase console → **Realtime Database → Rules**.
2. Replace everything with the contents of `firebase-rules.json` → **Publish**.

With these rules, visitors can:
- add new recipes, which are published immediately (`approved: true`) when every field except the name is filled in
- read only recipes with `approved: true`
- not edit or delete anything

## 3. Moderate recipes
Firebase console → **Realtime Database → Data → recipes**.
- To hide a recipe, change `approved` to `false`.
- To remove one completely, delete the entry with the trash icon.

The database address is set in `index.html` (`FIREBASE_URL`, near the bottom).
