## Deploy
1. Install Wrangler: `npm install -g wrangler`
2. Authenticate once: `wrangler login`
3. Deploy this folder to the `forms` project:
   ```bash
   wrangler pages deploy . --project-name forms
   ```
   The `pages_build_output_dir` is set to the folder root, so every HTML file here will be uploaded as-is.