# How to Publish the Website  

I'm using Jekyll to publish the website.  

## Running the Website Locally  

During development, you can serve the website locally and automatically detect changes by running the following command:  

```powershell
bundle exec jekyll serve
```

## Deploying Changes  

Once development is complete:  

1. Push your branch to the repository.  
2. Create a merge request to merge it into the `master` branch.  
3. Once merged, the website will be updated with CI/CD.

# Troubleshooting

## No GitHub API authentication can be found

When you see this message:
```
GitHub Metadata: No GitHub API authentication could be found. Some fields may be missing or have incorrect data.
```

You need to update the token.

1. First, regenerate the token in GitHub.
   
   The simplest way is to regenerate the token named `Jekyll - GitHub metadata.`

2. Update the environment variable:
```powershell
setx JEKYLL_GITHUB_TOKEN "ghp_your_token_here"
# Restart your terminal so the new environment variable is picked up
bundle exec jekyll serve
```