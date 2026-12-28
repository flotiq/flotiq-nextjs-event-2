<a href="https://flotiq.com/">
    <img src="https://editor.flotiq.com/fonts/fq-logo.svg" alt="Flotiq logo" title="Flotiq" align="right" height="60" />
</a>

Next JS starter for events with Flotiq source
===========================

Kick off your project with this hello-world boilerplate. This starter ships with the main Next JS configuration files you might need to get up and running blazing fast with the blazing fast app generator for React.
Check out live demo: [https://flotiq-nextjs-event-2.netlify.app](https://flotiq-nextjs-event-2.netlify.app) 

> [!NOTE]
> On the main branch, you can see a project based on the Next.js app router. This setup leverages the latest routing capabilities provided by Next.js, offering improved performance and flexibility. On the `page-router` branch, there is a starter that uses an older version of routing, specifically the page router. This version might be more familiar to those who have worked with previous iterations of Next.js.

## Quick start

1. **Start the project from template using npx**

    ```bash
    git clone https://github.com/flotiq/flotiq-nextjs-event-2.git my-hello-world-starter
    ```
2. **Import example data from starter to Flotiq**
   
   ```bash
   npm i -g flotiq-cli
   cd my-hello-world-starter
   flotiq import .flotiq [flotiqApiKey]
   ```
   _Note: You need to put your Read and write API key as the `flotiqApiKey` for import to work, You don't need any content types in your account._

3. **Configure application**

   The next step is to configure our application to know from where it has to fetch the data.
   Flotiq provides a tool for automatically populating `.env` files with your Flotiq API keys.
   
   ```bash
   npx flotiq-setup
   ```

   After executing this command, a browser window will open with the Flotiq login screen. Upon successful authentication,
   the command will automatically generate appropriately filled .env files for you.
   
   _Note: If there are existing .env files in the project, flotiq-setup may overwrite them._   

4. **Install dependencies**

   Navigate into your new site’s directory and run

   ```bash
   yarn install
   ```
   
5. **Flotiq SDK - generate types**

   This project uses the [Flotiq API SDK](https://github.com/flotiq/flotiq-api-js-sdk) (`@flotiq/flotiq-api-sdk`), a type-safe
   client for the Flotiq API. Types for the content types on your Flotiq account are kept in `flotiq-api.d.ts`.

   To add Flotiq to your own Next.js project you can use the flotiq-nextjs-setup CLI. It will not only install the SDK and generate types, but will also add a content cache revalidation endpoint, handle draft mode for unpublished content on Flotiq and more. To use the flotiq-nextjs-setup CLI simply run the setup:

   ```bash
   npx flotiq-nextjs-setup
   ```

   If you want to read more about our flotiq-nextjs-setup CLI, refer to our [Flotiq NextJS docs](https://flotiq.com/docs/Universe/nextjs/nextjs-setup/).

   In this project the SDK is already installed. To generate types for the content types on your account, make sure `FLOTIQ_API_KEY` is set in your `.env` file and run:

   ```bash
   npx flotiq-api-typegen
   ```

   Now you can use the `Flotiq` class for easy and type-safe communication with the Flotiq API:

   ```javascript
   import { Flotiq } from '@flotiq/flotiq-api-sdk';

   const api = new Flotiq({ apiKey: process.env.FLOTIQ_API_KEY });
   const response = await api.content.event.list({ limit: 10 });
   ```

   Examples of its usage can be found in the `lib/event.js` file of this project or in the
   [Flotiq API SDK repository](https://github.com/flotiq/flotiq-api-js-sdk).

   _Note: If you make any changes (additions or deletions) to the `content type definitions` in your Flotiq account, rerun `npx flotiq-api-typegen` to update `flotiq-api.d.ts`._

6. **Start developing.**

   Navigate into your new site’s directory and start it up.

    ```shell
    yarn dev
    ```

7. **Open the source code and start editing!**

   Your site is now running at `http://localhost:3000`!

   Open the `my-hello-world-starter` directory in your code editor of choice and edit `pages/index.js`. Save your changes and the browser will update in real time!

8. **Manage your content using Flotiq editor**

   You can now easily manage your content using [Flotiq editor](https://editor.flotiq.com)
   
   _Note: After changes (additions or edits) to the `content type definitions` in your Flotiq account, rerun `npx flotiq-api-typegen`
   to update the types in `flotiq-api.d.ts`._

## Deploy

Deploy this starter with one click on [Vercel](https://vercel.com/):

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fflotiq%2Fflotiq-nextjs-event-2&env=FLOTIQ_API_KEY&envDescription=Variables%20needed%20for%20the%20application.&envLink=https%3A%2F%2Fflotiq.com%2Fdocs%2FAPI%2F)

You can also deploy this project to [Heroku](https://www.heroku.com/) in 3 minutes:

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/flotiq/flotiq-nextjs-event-2)

Or to [Netlify](https://www.netlify.com/):

[![Deploy](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https%3A%2F%2Fgithub.com%2Fflotiq%2Fflotiq-nextjs-event-2)

## Learning Next.js

Looking for more guidance? Full documentation for Next.js lives [on the website](https://nextjs.org/). Here are some places to start:

- **To dive straight into code samples, head [to the Next.js documentation](https://nextjs.org/docs/getting-started).** In particular, check out the _Guides_, _API Reference_, and _Advanced Tutorials_ sections in the sidebar.

## Collaborating

If you wish to talk with us about this project, feel free to hop on our [![Discord Chat](https://img.shields.io/discord/682699728454025410.svg)](https://discord.gg/FwXcHnX).

If you found a bug, please report it in [issues](https://github.com/flotiq/flotiq-nextjs-event-2/issues).
