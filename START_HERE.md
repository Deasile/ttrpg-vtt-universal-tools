# ttrpg-vtt-universal-tools

## Project Overview

**ttrpg-vtt-universal-tools** is an open-source project to create a universal character sheet and virtual tabletop (VTT) toolkit for tabletop role-playing games (TTRPGs).  
**Goals:**
- Import/export/convert character sheets between Fantasy Grounds, D&D Beyond, Roll20, Foundry, SW5e, and more
- Offer a web, mobile, and Discord interface for character management and play
- Enable Fantasy Grounds integration (via plugin/module)
- Free, open-source, and community-driven

---

## Recommended Tools & Extensions for Visual Studio Code

Install these from the VS Code Extensions Marketplace for optimal workflow:

- **GitHub Pull Requests and Issues**  
  (github.vscode-pull-request-github)
- **Prettier - Code Formatter**  
  (esbenp.prettier-vscode)
- **ESLint**  
  (dbaeumer.vscode-eslint)
- **Python**  
  (ms-python.python)
- **Jupyter**  
  (ms-toolsai.jupyter) - for prototyping in notebooks
- **Node.js Extension Pack**  
  (waderyan.nodejs-extension-pack)
- **npm Intellisense**  
  (christian-kohler.npm-intellisense)
- **Thunder Client**  
  (rangav.vscode-thunder-client) - for API testing
- **REST Client**  
  (humao.rest-client)
- **Discord Presence**  
  (icrawl.discord-vscode)
- **Live Server**  
  (ritwickdey.liveserver) - for static web development
- **Docker**  
  (ms-azuretools.vscode-docker) - optional for containerization
- **Markdown All in One**  
  (yzhang.markdown-all-in-one)
- **YAML**  
  (redhat.vscode-yaml)

---

## File Structure

```
ttrpg-vtt-universal-tools/
│
├── converters/             # Data format converters (XML, JSON, etc.)
├── plugins/
│   └── fantasygrounds/     # Fantasy Grounds plugin/module (Lua/C#)
├── discord-bot/            # Discord integration (Node.js or Python)
├── web-app/                # Web interface (React, Vue, etc.)
├── mobile-app/             # (Optional) Mobile code (React Native/PWA)
├── browser-extension/      # (Optional) Browser add-ons for D&D Beyond, etc.
├── docs/                   # Documentation, guides, and API reference
├── .gitignore
├── README.md
├── LICENSE
└── package.json            # If using Node.js
```

---

## Step-by-Step Instructions

### 1. Create the GitHub Repository

1. Go to [GitHub](https://github.com/new)
2. Name: `ttrpg-vtt-universal-tools`
3. Add a description (optional)
4. Set to **Public**
5. Add a README (optional, you can also add locally)
6. Add a `.gitignore` (Node, Python, etc. as fits your plan)
7. Choose a license (MIT recommended for open source)

Clone the repo locally:
```sh
git clone https://github.com/YOUR_USERNAME/ttrpg-vtt-universal-tools.git
cd ttrpg-vtt-universal-tools
```

---

### 2. Initialize the Project in VS Code

- Open the project folder in Visual Studio Code.
- Use the **Terminal** (`Ctrl+``) to run setup commands:
  - For Node.js:  
    ```sh
    npm init -y
    ```
  - For Python:  
    ```sh
    python -m venv venv
    source venv/bin/activate  # or .\venv\Scripts\activate on Windows
    ```
- Create your file/folder structure as shown above.
- Commit and push the initial structure:
  ```sh
  git add .
  git commit -m "Initial project structure"
  git push
  ```

---

### 3. Set Up GitHub Pages (for static web interfaces)

1. Add your web app (e.g., React, Vue) in the `/web-app` directory.
2. Build the app:
   ```sh
   cd web-app
   npm install
   npm run build
   ```
3. Move/copy the build output to a `/docs` folder in your repo root (GitHub Pages can serve from `/docs`).
4. On GitHub, go to **Settings > Pages**.
5. Under "Source," select `main` branch and `/docs` folder.
6. Save—your site will be at `https://YOUR_USERNAME.github.io/ttrpg-vtt-universal-tools/`

#### For React:
- Optionally add `"homepage": "."` in `package.json` to ensure correct relative paths for GitHub Pages.

---

### 4. Deploy to Vercel or Netlify (for dynamic or more robust web hosting)

#### **Vercel**
1. Go to [Vercel](https://vercel.com/)
2. Sign in with GitHub
3. Click "New Project" and import your repo
4. Follow prompts (Vercel auto-detects React, Vue, etc.)
5. Deploy—your app gets a live URL (e.g., `https://ttrpg-vtt-universal-tools.vercel.app`)

#### **Netlify**
1. Go to [Netlify](https://www.netlify.com/)
2. Sign up with GitHub
3. Click "Add New Site" > "Import an existing project"
4. Connect your GitHub repo
5. Set build command (`npm run build`) and publish directory (`web-app/build` or `/docs`)
6. Deploy and get a live URL

---

## Additional Tips

- Use Issues and Discussions on GitHub to track features and gather feedback.
- Document your API and data models in `/docs`.
- Set up GitHub Actions for CI/CD (optional, but recommended).
- Invite collaborators early!

---

## Next Steps

- Draft your universal character JSON schema in `/docs/character-schema.json`
- Start your first converter script in `/converters/`
- Begin the web interface in `/web-app/`
- Push changes frequently and update your README!

---

*Happy coding!*