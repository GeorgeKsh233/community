# NITM-SOSC — Digital Community Tree

> **Beyond learning. Into building.**

An open-source, interactive **Digital Community Tree** for the NIT Manipur Students' Open Source Community (**NITM-SOSC**). Every contributor creates their own personal webpage inside `members/<your-github-username>/index.html`, and the root `index.html` automatically unfolds the entire community as an interactive tree and searchable directory.

## Repository Structure

```text
.
├── index.html                        # Interactive Digital Tree + Directory
├── README.md
└── members/
    ├── members.json                  # Central contributor registry (1 small object per member)
    ├── _template/
    │   └── index.html                # Copy-paste HTML/CSS starter page for beginners
    └── maverickyumnam/
        └── index.html                # Example live member page
```

## How to Add Yourself to the Tree (5-Minute First PR)

1. **Fork** this repository to your own GitHub account and **clone** your fork:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
2. **Create a new branch:**
   ```bash
   git checkout -b add-<your-username>
   ```
3. **Create your folder & website:**
   - Copy `members/_template/index.html` into `members/<your-username>/index.html`.
   - Customize it with any HTML/CSS/JS you want! (Keep the `../../index.html` back-link so visitors can return to the tree.)
4. **Register your leaf in `members/members.json`:**
   Append your entry to the JSON array:
   ```json
   {
     "name": "Your Full Name",
     "github": "your-github-username",
     "role": "Contributor",
     "track": "Frontend & Web",
     "year": "B.Tech CSE",
     "tagline": "One sentence about what you're learning or building.",
     "tags": ["HTML", "CSS", "Git"],
     "folder": "members/your-github-username/index.html",
     "isTemplate": false
   }
   ```
5. **Commit, push, and open a Pull Request:**
   ```bash
   git add .
   git commit -m "feat: add <your-username> to digital tree"
   git push -u origin add-<your-username>
   ```
   Open GitHub and click **Compare & pull request**. Once a maintainer merges it, your leaf goes live!

## Deploying Live with GitHub Pages (Maintainer Setup)

1. Push these files to a public repo in `NITM-SOSC` (for example, `NITM-SOSC/digital-tree` or `NITM-SOSC/NITM-SOSC.github.io`).
2. Go to **Settings → Pages → Build and deployment**.
3. Set **Source** to `Deploy from a branch`, select `main` and `/ (root)`, and click **Save**.
4. Your live community tree URL will appear in ~60 seconds.
