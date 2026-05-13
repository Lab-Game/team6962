# Deploying This Site

This site is ready for GitHub Pages.

## Option 1: Upload Through GitHub

1. Create a new repository on GitHub.
2. Upload every file in this folder to the repository.
3. Open the repository's Settings.
4. Go to Pages.
5. Set Source to "Deploy from a branch".
6. Set Branch to `main` and Folder to `/root`.
7. Save.

GitHub will publish the site at a URL like:

`https://your-github-username.github.io/repository-name/`

## Option 2: Push With Git

After creating an empty GitHub repository, run these commands from this folder:

```sh
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git branch -M main
git push -u origin main
```

Then enable GitHub Pages in Settings as described above.

## Custom Domain

To use `team6962.com`, open Settings > Pages in GitHub, add the custom domain, then update the domain's DNS records to point to GitHub Pages.
