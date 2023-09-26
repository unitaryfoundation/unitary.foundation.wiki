## About the Site

This website is built using [Astro](https://astro.build/). Astro is a powerful, but simple, web framework for bulding fast content sites with added interactivity. Much of the site are static pages where all of the content is generated into HTML as build time, however some parts of the site are dynamic, allowing for features such as filtering. These areas are powered by React. Astro has [fantastic docs](https://docs.astro.build/en/getting-started/) should you need to a reference on features it provides, however we will document common change use cases in this wiki.

## Working Locally

To work on the site in a local environment, follow these steps:

1. Install pnpm (https://pnpm.io/installation)
2. On the command line, while inside the project directory, run `pnpm install`  
*This will install necessary dependencies*
3. Create a .env file and give it the following content:  
*PUBLIC_CLOUDINARY_CLOUD_NAME=dcz4ywuer  
PUBLIC_CLOUDINARY_UPLOAD_PRESET=o3bwa6xw*
4. On the command line, while inside the project directory, run `pnpm dev`  
*This will start the local Astro development server. By default your server will be accessible at http://localhost:3000/ but the output will output where it is.*
5. Make changes, your changes should live reload in the browser