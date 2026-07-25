# Academic Personal Website Template

A simple academic website for students, postdocs, and faculty. It uses only HTML and CSS: there is no framework to install, no build command, and no required programming language.

## Included pages

- `index.html` — homepage, introduction, interests, and news
- `research.html` — working papers, publications, and current projects
- `teaching.html` — teaching experience and course materials
- `cv.html` — link to a PDF curriculum vitae
- `contact.html` — email, office, and professional profiles
- `404.html` — page shown when a visitor follows a broken URL
- `style.css` — colors, spacing, typography, and mobile layout
- `assets/` — PDFs and other downloadable files

## Quick start

1. Download or clone this repository.
2. Open `index.html` in a web browser. The site works immediately without installing anything.
3. Open the HTML files in a text editor such as Visual Studio Code.
4. Use the editor's **Find in Files** feature to replace every instance of:
   - `Your Name`
   - `University Name`
   - `your.email@university.edu`
   - `your-username`
5. Replace the sample text on each page with your own information.
6. Put your CV in `assets/` and name it `cv.pdf`.
7. Replace or remove the sample links to papers, code, course materials, and profiles.
8. Open every page in your browser and test the navigation and links.

Do not rename `index.html`; web hosts use that filename as the homepage.

## Editing the site

Each page has the same header, navigation bar, and footer. If you change your name, title, university, email, or navigation links, make the same change in all five main HTML files and `404.html`.

Common HTML patterns:

```html
<a href="assets/paper.pdf">Paper</a>
<a href="https://example.com">External website</a>
<a href="mailto:name@university.edu">name@university.edu</a>
```

To add another research or teaching entry, copy an entire `<article class="item">...</article>` block and edit the copy. To remove a page, delete its navigation link from every HTML file before deleting the page itself.

### CV preview

The CV page includes an optional embedded PDF preview inside an HTML comment. After adding `assets/cv.pdf`, remove the opening and closing comment markers around the `<iframe>` if you want the PDF displayed directly on the page. The download button works without the preview.

### Colors and width

The main design settings are at the top of `style.css`. Change `--accent` and `--accent-dark` to alter the link and button color. Change `max-width` in the `body` rule to make the site wider or narrower.

## Test locally

The simplest test is to double-click `index.html`. For a more accurate local preview, open a terminal in the repository folder and run one of these commands:

```bash
python -m http.server 8000
```

or on some Windows systems:

```bash
py -m http.server 8000
```

Then visit `http://localhost:8000`. Stop the server with `Ctrl+C`.

## Publish with GitHub Pages

1. Create a new public GitHub repository. For a site at `https://USERNAME.github.io`, name the repository exactly `USERNAME.github.io`. Any other repository name produces a site at `https://USERNAME.github.io/REPOSITORY/`.

2. Open the new repository on GitHub.

3. On the repository’s main page, select **Add file → Upload files**.

4. Drag the contents of the website template folder into the upload area. Upload the individual files and the `assets` folder—not the ZIP file or the enclosing website template folder.

5. At the bottom of the page, select **Commit changes**.

6. Confirm that `index.html`, `style.css`, and the other website files appear directly on the repository’s main page.

7. Open **Settings → Pages**.

8. Under **Build and deployment**, choose **Deploy from a branch**.

9. Select the `main` branch and `/ (root)`, then click **Save**.

10. Return to the repository’s main page and make one new commit to trigger the initial deployment. For example:

    - Open `README.md`.
    - Select the pencil icon.
    - Make a small legitimate edit.
    - Select **Commit changes** and commit directly to `main`.

11. Open the repository’s **Actions** tab. Wait for the **pages build and deployment** workflow to finish with a green checkmark.

12. Return to **Settings → Pages**. The published website link should now appear at the top of the page.

After the initial deployment, every new commit to `main` will automatically update the published website.

## Publish with Netlify

### Drag-and-drop method

1. Sign in to Netlify and open the site deployment page.
2. Drag the entire project folder into the deployment area.
3. Netlify will publish the site and assign a temporary address.
4. Open the site's domain settings to choose a clearer available name.

### Connect a GitHub repository

1. Push the project to GitHub.
2. In Netlify, choose **Add new project → Import an existing project**.
3. Select GitHub and choose the repository.
4. Leave the build command blank and use the repository root as the publish directory.
5. Deploy the site. Future pushes to the selected branch will redeploy automatically.

## Updating the website

Edit the local files, preview them, and then upload or push the changed files again. Browsers sometimes keep an older copy of `style.css`; use a hard refresh (`Ctrl+F5` on Windows or `Cmd+Shift+R` on macOS) if a style change does not appear.

## Before publishing checklist

- [ ] All instances of the sample name, university, email, and username are replaced.
- [ ] Sample research, teaching, news, and contact details are replaced or removed.
- [ ] `assets/cv.pdf` exists and opens correctly.
- [ ] Every navigation link works on desktop and mobile.
- [ ] Every external link and downloadable file works.
- [ ] The page titles and description text in each `<head>` are accurate.
- [ ] The copyright notice in `LICENSE` uses the name you want associated with the template, if you wish to change it.

## Frequently asked questions

**Why did my website not update immediately?**  
Deployment may take a few minutes. After it finishes, hard-refresh the page. Also confirm that you edited the branch and folder selected in the host's publishing settings.

**How do I add a profile picture?**  
Place the image in `assets/`, then add `<img src="assets/photo.jpg" alt="Portrait of Your Name">` where you want it in `index.html`. Add CSS rules for the image in `style.css` if you want to control its size or shape.

**Can I remove a page?**  
Yes. Remove its link from the navigation bar in every HTML file, then delete the page file.

**How do I add Google Scholar or another profile?**  
In `contact.html`, replace the sample URL in the relevant `<a href="...">` link. Delete any profile list item you do not use.

**Why does a PDF link return “not found”?**  
The file named in the link must exist inside `assets/`, including the same capitalization. For example, `assets/cv.pdf` and `assets/CV.pdf` are different filenames on most web hosts.

## License

This template is available under the [MIT License](LICENSE). The default copyright holder is the template's contributors; you may replace it with the creator's name before sharing the repository. 
