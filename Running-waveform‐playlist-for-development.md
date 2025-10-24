**NOTE:** You may need to install Ruby and `jekyll`:

https://jekyllrb.com/docs/installation/

In case of issues with jekyll:

```bash
chruby 3.1.3
ruby -v
```


```bash
cd waveform-playlist

nvm use 14 # or nvm use 16.13

npm i # or npm ci

# waveform-playlist commands

# loads the library from "dist/waveformp-playlist/js"
npm start

# Will generate the "waveform-playlist.umd.js" library at "../src/pages/composition/scripts" for development
npm run dev-hiaudio

# Will generate the "waveform-playlist.umd.js" library at "../src/pages/composition/scripts" for PRODUCTION
npm run prepare-and-copy


# WORK ON THE BRANCH: hiaudiodev
git checkout hiaudiodev

# We avoid using main branch. For a new task we "checkout -b" from hiaudiodev and when finished we always merge into hiaudiodev

git pull origin hiaudiodev

git checkout -b <newdevtask>

git push origin <newdevtask>
```


- To check everything is working as expected go to the browser and open: 

http://localhost:8080/waveform-playlist/web-audio-editor.html

- Do changes at code and to build a new version run:  `npm run prepare-and-copy`

- The built version will be located at `hiaudio_webapp` folder in the following path: `src/pages/composition/scripts/waveform-playlist.umd.js`

### Keep up to date `waveform-playlist` submodule:

```bash
git submodule update --recursive --remote --merge
```