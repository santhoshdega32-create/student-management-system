# Student Management System (Portfolio Demo)

Built for Dega Santhosh. Open `index.html` in a browser. Enter any display name to access the **demo login**. It is not authentication.

Features: responsive sidebar, light/dark mode, student CRUD, branch and year charts, localStorage, search, CSV export for Excel.

## Publishing on GitHub Pages
1. Create a **new** repository named `student-management-system` on GitHub (do not replace your existing portfolio repository).
2. Upload `index.html`, `style.css`, `script.js` and `README.md` to its root.
3. Repository Settings > Pages > Build and deployment > Deploy from a branch > `main` > `/(root)` > Save.
4. The expected project URL format is `https://santhoshdega32-create.github.io/student-management-system/` once GitHub publishes it.

**Privacy:** This static site has no backend, database or secure login. Browser LocalStorage is not private or access-controlled. Only enter fictional test records. Do not publish real student records or credentials.

**Existing data:** Uses the original `students` localStorage key, so records in the same browser and origin are retained. CSV exports open in Excel; they are not native `.xlsx` files.
