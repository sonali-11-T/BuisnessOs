BUSINESSOS ADVANCED DASHBOARD - VERCEL DEPLOYMENT

Contents:
- index.html: the complete static dashboard
- vercel.json: minimal Vercel configuration

Deploy:
1. Extract this ZIP on your computer.
2. Open https://vercel.com/new
3. Choose the option to deploy a project, or drag and drop the extracted project folder if the dashboard offers it.
4. If importing through Git, upload these files to the root of a repository and import that repository into Vercel.
5. No build command or framework preset is required for this static HTML project. Set the output directory to the project root (or leave it as the default for a static project).

Notes:
- The dashboard uses Chart.js from jsDelivr CDN, so the deployed site needs internet access for charts.
- The included figures are fictional demo data.
- Data changes are stored in the visitor's browser local storage; they are not shared across devices or users and there is no connected database or login system.
