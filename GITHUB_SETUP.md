# GitHub Setup Instructions

## Step 1: Configure Git (if not already done)

If you haven't configured git globally, run these commands (replace with your actual GitHub email and name):

```bash
git config --global user.email "your-email@example.com"
git config --global user.name "Your Name"
```

Or if you only want to set it for this repository:

```bash
git config user.email "your-email@example.com"
git config user.name "Your Name"
```

## Step 2: Create Initial Commit

The repository has been initialized. Now create the initial commit:

```bash
cd "C:\Users\polus\OneDrive\Desktop\Fuel-Efficiency-main"
git commit -m "Initial commit: Fuel Efficiency Predictor for Indian vehicles"
```

## Step 3: Create Repository on GitHub

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Repository name: `fuel-efficiency-predictor` (or any name you prefer)
5. Description: "Machine Learning model to predict fuel efficiency (km/l) for Indian market vehicles"
6. Choose Public or Private
7. **DO NOT** initialize with README, .gitignore, or license (we already have these)
8. Click "Create repository"

## Step 4: Connect Local Repository to GitHub

After creating the repository on GitHub, you'll see instructions. Use these commands (replace `YOUR_USERNAME` with your GitHub username):

```bash
git remote add origin https://github.com/YOUR_USERNAME/fuel-efficiency-predictor.git
git branch -M main
git push -u origin main
```

Or if you prefer SSH:

```bash
git remote add origin git@github.com:YOUR_USERNAME/fuel-efficiency-predictor.git
git branch -M main
git push -u origin main
```

## Step 5: Verify

Go to your GitHub repository page and verify all files are uploaded correctly.

## Quick Command Reference

If you've already configured git and want to do it all at once:

```bash
# Configure git (if needed)
git config user.email "your-email@example.com"
git config user.name "Your Name"

# Create commit
git commit -m "Initial commit: Fuel Efficiency Predictor for Indian vehicles"

# Add remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/fuel-efficiency-predictor.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## Troubleshooting

- **Authentication issues**: You may need to use a Personal Access Token instead of password. Generate one at: GitHub Settings > Developer settings > Personal access tokens
- **Repository name mismatch**: Make sure the repository name in the remote URL matches your GitHub repository name

