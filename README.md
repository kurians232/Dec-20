# Work2Hire HTML Demo - Vercel deployment

This is a static, browser-only demonstration application. It has no server/database, authentication, or secure multiuser functionality. Demo data is fictional and changes persist only in each browser's localStorage. Do not enter confidential business data.

## Deploy using Vercel dashboard
1. Extract the ZIP.
2. Create a GitHub repository and upload `index.html` and `vercel.json` to the repository root.
3. In Vercel, choose **Add New > Project**, import the GitHub repository.
4. Framework preset: **Other**. Root directory: repository root. No build command or output directory needed for this static HTML site.
5. Deploy. Vercel will provide a deployment URL.

## Deploy using Vercel CLI
From this folder:

```sh
npx vercel
```

Follow the prompts. For a production deployment of this *demo*:

```sh
npx vercel --prod
```

This does not make the app enterprise-ready. Before production business use, implement authentication, database isolation, server-side validation and permissions.
