## Manual Deployment of site content to docs site.

If you prefer more control or need to handle this manually:

1. Build the Documentation: Run:

```bash
mkdocs build
```

This generates your static site files in the site folder.

3. Switch to the gh-pages Branch:

```bash
git checkout gh-pages
```

Copy Files from the site Folder: Replace the content of the branch with the files in your site folder:

```bash
cp -r ../path-to-site-folder/* .
```

Commit and Push:

```bash
git add .
git commit -m "Update GitHub Pages"
git push origin gh-pages
```
Return to Your Main Branch:

```bash
git checkout main
```

---

## Option 3: Automate with GitHub Actions

You can automate the deployment process using GitHub Actions. This is useful for CI/CD workflows.

1. Create a .github/workflows/deploy.yml file in your repository with the following content:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - name: Checkout code
      uses: actions/checkout@v3

    - name: Set up Python
      uses: actions/setup-python@v3
      with:
        python-version: '3.x'

    - name: Install dependencies
      run: |
        pip install mkdocs mkdocs-material

    - name: Deploy to GitHub Pages
      run: |
        mkdocs gh-deploy --force

```

2. Push the changes to your main branch. The workflow will automatically build and deploy your site to the gh-pages branch whenever you push updates to main.

Notes

- Ensure that GitHub Pages is set to serve content from the gh-pages branch in your repository settings.
- Using mkdocs gh-deploy is often the easiest and fastest option for deploying your changes.

---

## Option 3 Details

Steps to Create the .github Folder and Workflow File

1. Create the .github Folder: In your repository root, create a folder named .github.

```bash
mkdir .github
```

2. Create the workflows Subfolder: Inside the .github folder, create a subfolder named workflows.

```bash
mkdir .github/workflows
```

3. Add the Workflow File: Inside the workflows folder, create the deploy.yml file.

```bash
nano .github/workflows/deploy.yml
```

Or use your preferred text editor (e.g., VS Code, Vim).

4. Paste the Workflow Content: Add the following content to the deploy.yml file:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - name: Checkout code
      uses: actions/checkout@v3

    - name: Set up Python
      uses: actions/setup-python@v3
      with:
        python-version: '3.x'

    - name: Install dependencies
      run: |
        pip install mkdocs mkdocs-material

    - name: Deploy to GitHub Pages
      run: |
        mkdocs gh-deploy --force

```

4.5 Add deplay.yml to git

```bash
git add .github/workflows/deploy.yml
git commit -m "Add GitHub Actions workflow for deployment"

```

5. Commit and Push the Changes: Save and commit the changes to your repository.

```bash
git add .github/workflows/deploy.yml
git commit -m "Add GitHub Actions workflow for deploying to GitHub Pages"
git push origin main
```

---

## What Happens Next?

Once the workflow is in place:

- Every time you push changes to the main branch, GitHub Actions will automatically build your MkDocs site and deploy it to the gh-pages branch.
- You can monitor the workflow runs in the Actions tab of your GitHub repository.