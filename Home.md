Welcome to the codex-blackboard wiki!

Running codex-blackboard on codexian.us:
```
$ cd codex-blackboard-2020
$ meteor build --directory /home/codex/codex-blackboard-deploy
$ cd ~/codex-blackboard-deploy/bundle
$ (cd programs/server && npm install)
$ nave use 8.17.0
$ export MONGO_URL=''
$ export ROOT_URL='https://codexian.us'
$ export PORT=3000
$ node main.js
```