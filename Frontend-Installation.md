Hi there, it is my pleasure to introduce you how to launch this WordPress theme rewritten with Vue and Nuxt.

This is a frontend application which must cooperate with a backend. Luckily, WordPress provides us with REST APIs so that we no longer have to write the backend to show the demonstration. I have deployed a WordPress container on my own server. So we can access the REST APIs by simply setting the backend address to [https://black.ipangbo.cn/wp-json](https://black.ipangbo.cn/wp-json).

This documentation will assume you want to fetch WordPress REST API on ipangbo.cn. If you want to install a WordPress instance on your local machine, please refer to [this link](https://github.com/UOA-CS732-SE750-Students-2023/cs732-se75-assignment-ipangbo/wiki/Backend-installation).

## ⬇️ Download the Source Code

To start with, you should download the source code:

```bash
git clone https://github.com/UOA-CS732-SE750-Students-2023/cs732-se75-assignment-ipangbo.git
```

Then, you need to install relatives by `npm`. **Warning:**Do not use `yarn`. It could occur unknown errors.
```bash
cd cs732-se75-assignment-ipangbo
npm i
```

## ⚙ Runtime Configuration

The `nuxt.config.ts` file in the root directory stores significant variables that control the appearance of this web application.

Here is the detailed configuration references:

- `blogTitle`: The name of the website that will appear on the label of your browser.
- `baseURL`: IMPORTANT. Please fill in the prefix of the WordPress REST API. If you want to use the API provided by ipangbo.cn, you could assign this value as `https://black.ipangbo.cn/wp-json/wp/v2`. If you installed a local WordPress instance, please toggle the comment or fill in your own address.
- `authorName`: The name on the top of the sidebar, below the avatar.
- `authorSlogan`: The slogan displayed below the name.
- `sideNavigation`: A series of useful links displayed in the sidebar. Note that `link` must be a valid route of this web application.
- `musicBoxPlayList`: An array of musics that will appear in the music box component in the sidebar.
- `newestAmountInCarousel`: The amount of newest posts slides that will be displayed in the carousel. Note that no matter what the value is, all the pinned posts will be displayed. You can set which posts are pinned in the WordPress dashboard.
- `categoriesOnIndexPage`: Set categories that will show on the home page. Note that only categories in this list have their route.

## 🚀 Deployment

### Run the development server

You can run the code below to start the development server after you have changed the directory to the root of the project:

```
npm dev run
```

### Build and run

This is a Nuxt SSR (Server Side Rendering) application, so you should run a nitro server when you are deploying.

To generate built code and boot entry, run:
```bash
npm run build
```

Then you will find a `.output` directory in the root folder of the project. You can copy the `.output` directory and rename the folder. Assume that you renamed the folder to `rnuxt`. When you want to run the server, change to the parent directory of `rnuxt` folder, and run:

```bash
node rnuxt/server/index.mjs
```

