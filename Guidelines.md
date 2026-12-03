
# Website editing guide

This is a Jekyll website (Academic Pages template) that publishes itself whenever the `master` branch on GitHub changes. Edit and preview on your PC for as long as you like; nothing goes live until you push.

These steps are for Windows and PowerShell.

## 1. Install the tools (once)

- [Git](https://git-scm.com/downloads)
- [VS Code](https://code.visualstudio.com/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/), which saves installing Ruby and Node yourself. Open it and wait until it says it's running.

## 2. Download the project (once)

```powershell
cd $HOME\Documents
git clone https://github.com/Huzaifa-Naeem/Huzaifa-Naeem.github.io.git
cd Huzaifa-Naeem.github.io
git config core.autocrlf true
git switch -c draft
code .
```

`draft` is your private working branch. If this is your first time using Git, also set your identity:

```powershell
git config --global user.name "Your Name"
git config --global user.email "your-github-email@example.com"
```

## 3. Preview the site on your PC

Run these in the project folder.

Build the JavaScript file (once, and again only if you edit files in `assets/js`):

```powershell
docker run --rm -v "${PWD}:/app" -w /app node:24 sh -c "npm install -g uglify-js && uglifyjs assets/js/plugins/jquery.greedy-navigation.js assets/js/_main.js assets/js/theme.js -c -m -o assets/js/main.min.js"
```

Build the preview environment (once, takes a few minutes):

```powershell
docker compose build
```

Start the site (every time you work):

```powershell
docker compose run --rm --service-ports jekyll-site jekyll serve -H 0.0.0.0 -w --force_polling --config _config.yml,_config_docker.yml
```

Open http://localhost:4000. Save a file, wait a few seconds and refresh. Press `Ctrl+C` to stop.

The README says `docker compose up`, but `docker-compose.yaml` only runs `sleep infinity`, so that command alone won't start the site. Use the longer one above.

## 4. Edit your content

| To change | Edit |
| --- | --- |
| Name, bio, sidebar links | `_config.yml` (restart the preview afterwards) |
| Home page | `_pages/about.md` |
| Research page | `_pages/research.md` |
| CV page | `_pages/cv.md` |
| Top menu | `_data/navigation.yml` |
| Talks, teaching, publications | `_talks/`, `_teaching/`, `_publications/` |
| Blog posts | `_posts/`, named `YYYY-MM-DD-title.md` |
| PDFs | `files/` |
| Images | `images/` |

Save progress locally as often as you like:

```powershell
git add -A
git commit -m "work in progress"
```

## 5. Submit only the final version

When the preview looks right:

```powershell
git status                      # commit anything still listed first
git switch master
git pull
git merge --squash draft        # combines all your draft work
git status                      # check which files will be submitted
git commit -m "Update website"
git push origin master
```

GitHub receives one commit with your final changes, not your draft history. Git may open a browser to sign you in. You need write access to the repo.

Then check the **Actions** tab on GitHub. A green tick means the site has been deployed to https://huzaifa-naeem.github.io.

Before your next round of edits, start a fresh draft:

```powershell
git branch -D draft
git switch -c draft
```

Avoid editing on GitHub's website while you have a local draft, or you may get merge conflicts.

## Fix the CV link

The CV download link is probably broken. `_pages/cv.md` points to `CV_Muhammad_Huzaifa_Naeem.pdf`, but the file in `files/` had no `.pdf` extension when checked. This renames it:

```powershell
git mv files/CV_Muhammad_Huzaifa_Naeem files/CV_Muhammad_Huzaifa_Naeem.pdf
```

## Troubleshooting

- **Image not found:** include the extension in `_config.yml`, for example `avatar: "Profile_Picture_v1.png"`.
- **Config change not showing:** press `Ctrl+C`, start the site again, then press `Ctrl+F5` in the browser.
- **YAML errors:** indent with spaces, not tabs, and quote text containing `:` or `#`.
- **Sass "Deprecation Warning":** these don't stop the site. `Server running...` means it started.