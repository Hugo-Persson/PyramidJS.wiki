First off make sure you got TypeScript installed or install it with

```bash
npm i -g typescript
```

Then install clone the repo and install all dependencies, enter the directory you want the project to be located in and run

```bash
git clone https://github.com/Hugo-Persson/MyFramework.git
cd MyFramework
npm i
```

You can now compile the src folder into build with

```bash
npm run build
```

But I recommend using nodemon combined with ts-node for instant update on code changes, install nodemon and ts-node with

```bash
npm i -g nodemon ts-node
```

Then use following command to start the project with nodemon and automatically restart server on change.

```bash
npm run dev
```

Now you should be up and running