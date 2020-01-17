Welcome to the codex-blackboard wiki!

Running codex-blackboard on codexian.us:
```
$ cd codex-blackboard-2020
$ meteor build --directory /home/codex/codex-blackboard-deploy
$ cd ~/codex-blackboard-deploy/bundle
$ nave use 8.17.0
$ (cd programs/server && npm install)
$ export MONGO_URL='mongodb://127.0.0.1:27017/codex2020'
$ export ROOT_URL='https://codexian.us'
$ export PORT=3000
$ export METEOR_SETTINGS="$(cat private/settings.json)"
$ node main.js
```