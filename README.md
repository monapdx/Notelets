# 𝐍𝐎𝐓𝐄𝐋𝐄𝐓𝐒

![Obsidian Badge](https://img.shields.io/badge/Obsidian-7C3AED?logo=obsidian&logoColor=fff&style=flat-square)

𝐓𝐮𝐫𝐧 𝐎𝐛𝐬𝐢𝐝𝐢𝐚𝐧 𝐧𝐨𝐭𝐞𝐬 𝐢𝐧𝐭𝐨 𝐢𝐧𝐭𝐞𝐫𝐚𝐜𝐭𝐢𝐯𝐞 𝐦𝐢𝐧𝐢-𝐚𝐩𝐩𝐬.

<img src="https://raw.githubusercontent.com/monapdx/Notelets/refs/heads/main/banner.png">

<div align="center"><img src="https://raw.githubusercontent.com/monapdx/Notelets/refs/heads/main/assets/pink-checkmark.gif"> <img src="https://raw.githubusercontent.com/monapdx/Notelets/refs/heads/main/assets/html.gif">  <img src="https://raw.githubusercontent.com/monapdx/Notelets/refs/heads/main/assets/hot-pink-lab.gif"></div>

> 𝑵𝒐𝒕𝒆𝒍𝒆𝒕𝒔 𝑖𝑠 𝑎𝑛 𝑶𝒃𝒔𝒊𝒅𝒊𝒂𝒏 𝑝𝑙𝑢𝑔𝑖𝑛 𝑓𝑜𝑟 𝑐𝑟𝑒𝑎𝑡𝑖𝑛𝑔 𝑎𝑛𝑑 𝑖𝑚𝑝𝑜𝑟𝑡𝑖𝑛𝑔 𝑠𝑚𝑎𝑙𝑙 𝒇𝒓𝒐𝒏𝒕𝒆𝒏𝒅 𝒂𝒑𝒑𝒍𝒊𝒄𝒂𝒕𝒊𝒐𝒏𝒔 𝑑𝑖𝑟𝑒𝑐𝑡𝑙𝑦 𝑖𝑛𝑡𝑜 𝑦𝑜𝑢𝑟 𝑣𝑎𝑢𝑙𝑡. 𝐴 𝑁𝑜𝑡𝑒𝑙𝑒𝑡 𝑖𝑠 𝑠𝑡𝑖𝑙𝑙 𝑎𝑛 𝑜𝑟𝑑𝑖𝑛𝑎𝑟𝑦 𝑴𝒂𝒓𝒌𝒅𝒐𝒘𝒏 𝑛𝑜𝑡𝑒, 𝑏𝑢𝑡 𝑖𝑡𝑠 𝑒𝑚𝑏𝑒𝑑𝑑𝑒𝑑 𝐻𝑇𝑀𝐿, 𝐶𝑆𝑆, 𝑎𝑛𝑑 𝐽𝑎𝑣𝑎𝑆𝑐𝑟𝑖𝑝𝑡 𝑐𝑎𝑛 𝑟𝑒𝑛𝑑𝑒𝑟 𝑎𝑠 𝑎 𝑤𝑜𝑟𝑘𝑖𝑛𝑔 𝑖𝑛𝑡𝑒𝑟𝑎𝑐𝑡𝑖𝑣𝑒 𝑖𝑛𝑡𝑒𝑟𝑓𝑎𝑐𝑒 𝑖𝑛𝑠𝑖𝑑𝑒 𝑂𝑏𝑠𝑖𝑑𝑖𝑎𝑛.

Import a self-contained HTML file, import an entire frontend project folder, or start from a blank Notelet template and build directly in Obsidian.

## 𝐅𝐄𝐀𝐓𝐔𝐑𝐄𝐒

- **Create blank Notelets** with a ready-to-edit HTML/CSS/JavaScript starter template.
- **Import standalone HTML files** as interactive Obsidian notes.
- **Import frontend app folders** and preserve their local dependencies.
- **Inline local CSS and JavaScript** into the resulting Notelet.
- **Preserve interactive JavaScript behavior** including buttons, forms, drag-and-drop interfaces, dialogs, and other client-side functionality.
- **Persist `localStorage` data** through a Notelets storage bridge, so compatible mini-apps can keep their state between sessions.
- **Import referenced assets** such as GIFs, images, audio, video, and fonts into the vault.
- **Support dynamically referenced assets** such as JavaScript that later assigns `icon.src = "chores.gif"`.
- **Keep large binary assets out of Markdown.** Imported media is stored as normal vault files instead of being converted to giant base64 strings.
- **Keep the source editable.** Switch the note to Source mode whenever you want to edit the embedded application code.

## 𝐖𝐇𝐀𝐓 𝐈𝐒 𝐀 𝐍𝐎𝐓𝐄𝐋𝐄𝐓?

A Notelet is a Markdown note containing a fenced `notelet` block:

````markdown
---
notelet: true
notelet-version: 1
---

```notelet
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <style>
    body {
      font-family: system-ui, sans-serif;
    }
  </style>
</head>
<body>
  <button id="hello">Click me</button>

  <script>
    document.querySelector("#hello").addEventListener("click", () => {
      alert("Hello from a Notelet!");
    });
  </script>
</body>
</html>
```
````

In Reading mode, Notelets renders that block as an interactive iframe. In Source mode, the underlying HTML, CSS, and JavaScript remain directly editable inside the note.

## 𝐂𝐎𝐌𝐌𝐀𝐍𝐃𝐒

Notelets currently adds three commands to Obsidian:

- **Notelets: Create new Notelet** — creates a blank starter Notelet in the `Notelets` folder and opens it in Source mode.
- **Notelets: Import HTML as Notelet** — imports a single self-contained `.html` or `.htm` file.
- **Notelets: Import app folder as Notelet** — imports a frontend app directory, bundles local text dependencies, and copies referenced binary assets into the vault.

A ribbon button is also available for importing an HTML file as a Notelet.

## 𝐈𝐌𝐏𝐎𝐑𝐓 𝐀 𝐅𝐎𝐋𝐃𝐄𝐑

Folder import is intended for small frontend projects such as:

```text
my-app/
├── index.html
├── styles.css
├── script.js
└── images/
    ├── icon.gif
    └── background.png
```

When imported, Notelets will:

1. Find the app's HTML entry file, preferring `index.html` when present.
2. Inline referenced local stylesheets into the Notelet.
3. Inline referenced local JavaScript files into the Notelet.
4. Detect referenced binary assets in HTML, CSS, and JavaScript.
5. Copy those assets into a managed vault folder.
6. Rewrite their references so they resolve correctly when the Notelet is rendered.

The result looks roughly like this:

```text
Your Vault/
└── Notelets/
    ├── my-app.md
    └── _assets/
        └── my-app/
            ├── icon.gif
            └── background.png
```

The original source folder is no longer required after a successful import.

## 𝐀𝐒𝐒𝐄𝐓 𝐇𝐀𝐍𝐃𝐋𝐈𝐍𝐆

Handling assets has turned out to be a real pain in the ass, if you'll excuse the language. I'm working on restoring/fixing it, but if you have experienced with this aspect of development for Obsidian plugins, PLEASE feel free to submit an issue or pull request!

## 𝐏𝐄𝐑𝐒𝐈𝐒𝐓𝐄𝐍𝐓 𝐒𝐓𝐀𝐓𝐄

Many small frontend apps use `localStorage` for persistence. Sandboxed Notelets use a storage bridge so compatible apps can continue using familiar code such as:

```js
localStorage.setItem("my-app-state", JSON.stringify(state));
const saved = localStorage.getItem("my-app-state");
```

Notelets stores that data through the plugin so it can be restored when the Notelet is opened again.

## 𝐋𝐈𝐌𝐈𝐓𝐀𝐓𝐈𝐎𝐍𝐒

- Notelets is intended for **frontend-only** applications. It does not provide a backend server.
- Apps that depend on remote APIs, browser features restricted by Electron, authentication flows, or special origin/security requirements may not behave exactly as they do in a normal browser.
- Folder import focuses on common local HTML/CSS/JavaScript and asset-reference patterns rather than acting as a full production web bundler.
- Ambiguous duplicate asset filenames may require explicit relative paths in the source project.
- External resources remain external unless they are part of the selected local project and can be resolved during import.

## 𝐍𝐄𝐄𝐃 𝐂𝐔𝐒𝐓𝐎𝐌 𝐎𝐁𝐒𝐈𝐃𝐈𝐀𝐍 𝐖𝐎𝐑𝐊?

<img align="left" src="https://raw.githubusercontent.com/monapdx/Notelets/5081777813dcfbbbac4da35fe68cc6fab1f9f521/assets/obsidian-icon.svg" height="50">I develop custom Obsidian **[plugins](https://community.obsidian.md/plugins/skeletal)**, design **[themes](https://community.obsidian.md/themes/electrocution)**, and build purpose-driven **vaults**. My work focuses on extending Obsidian's native functionality, improving the user experience, and creating **personalized workflows** that adapt to how people actually work. 

**[I'm available for hire](https://ko-fi.com/O4O41XT7AO)** to develop custom plugins, themes, and vault setups tailored to your specific needs.
