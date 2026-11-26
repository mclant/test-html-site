# Matt Lant's personal website

A small personal site made with HTML, CSS, and JavaScript. There are no packages to install and no build step. The site works offline by opening `index.html` directly.

## 1. Open it on your computer

1. Open this project folder in Finder (or File Explorer).
2. Double-click `index.html`. It will open in your default browser.
3. If you change a file, save it and refresh the browser tab to see the change.

You do not need to run a server. All images and styles use relative paths, so keep `index.html`, `styles.css`, `script.js`, and the `images` folder together.

## 2. Put it on GitHub

This folder already contains a local Git repository. You can use [GitHub Desktop](https://desktop.github.com/) for the simplest setup:

1. Install GitHub Desktop and sign in to your GitHub account.
2. In GitHub Desktop, choose **File → Add local repository**, then select this project folder. If it says the folder is not a repository, choose **Create a repository here**.
3. Review the changed files, enter a short summary such as `Create personal website`, and click **Commit to main**.
4. Click **Publish repository**. Give it a name such as `matt-lant-site`, choose public or private, then publish it.
5. For later edits, commit the changes in GitHub Desktop and click **Push origin**. Your GitHub repository will update.

If GitHub Desktop shows a different branch name, commit and publish that branch instead. Do not add an extra README or `.gitignore` when creating a repository on GitHub separately; this project already has its files locally.

## 3. Deploy it on Netlify

1. Sign in to [Netlify](https://app.netlify.com/).
2. Open your team's **Projects** page and choose **Add new project → Import an existing project**.
3. Choose **GitHub**, authorize Netlify if asked, and select the repository you published above.
4. In the build settings, leave **Build command** empty. Set **Publish directory** to `.` (the project root). Leave **Base directory** empty.
5. Click **Deploy** or **Publish**. Netlify will give you a public site address.

Every future push to the connected GitHub repository will trigger a new deployment automatically. If you change the repository's default branch later, check Netlify's production branch setting.

## 4. Personalize the site

- **Your words:** Open `index.html` in any text editor. Search for `TEXT SWAP` comments to find the bio and draft project descriptions. You can also edit the headings, contact email, and INSEAD text directly there.
- **Your portrait:** Add your photo to `images`, then change the portrait `<img src="...">` in `index.html` to its filename. Update the `alt` text to describe the photo. Search for `IMAGE SWAP`.
- **Project images:** Put screenshots in `images`, then replace the `src` values for the two project images. Use descriptive `alt` text.
- **Project links:** Search for `LINK SWAP` in `index.html`. When you have a live URL, replace the “Project link coming soon” text with a link such as `<a href="https://example.com">View project ↗</a>`.
- **Colors and layout:** Edit the color variables near the top of `styles.css`. The dark mode colors are in the `prefers-color-scheme: dark` block below them.
- **Browser title and sharing preview:** Edit the `<title>`, description, and Open Graph tags in the `<head>` of `index.html`. After deployment, add your full site URL as `og:url` and change `og:image` to the full public URL of the social image. Social platforms generally need a public absolute image URL; the relative image works locally as a file but may not appear in link previews.

The illustrations in `images` are placeholders. The site uses system fonts, so you do not need to add font files.

## Helpful references

- [GitHub's guide to publishing an existing project with GitHub Desktop](https://docs.github.com/en/desktop/adding-and-cloning-repositories/adding-an-existing-project-to-github-using-github-desktop)
- [Netlify's guide to importing an existing repository](https://docs.netlify.com/manage/projects/add-new-project/)
