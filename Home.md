Welcome to the codex-blackboard wiki!

Running codex-blackboard on codexian.us:
```
$ cd codex-blackboard-2020
$ meteor build --directory /home/codex/codex-blackboard-deploy
$ ln -s ~/codex-blackboard-2020/private ~/codex-blackboard-deploy/bundle/
$ cd ~/codex-blackboard-deploy/bundle
$ nave use 8.17.0
$ (cd programs/server && npm install)
$ export DBNAME=codex2022
$ export MONGO_URL='mongodb://127.0.0.1:27017/'$DBNAME'?replicaSet=meteor'
$ export MONGO_OPLOG_URL='mongodb://127.0.0.1:27017/local?replicaSet=meteor&authSource='$DBNAME
$ export ROOT_URL='https://codexian.us'
$ export PORT=3000
$ export METEOR_SETTINGS="$(cat private/settings.json)"
$ node main.js
```

To update, re-run the `meteor build`, `ln -s`, and `npm install` steps before killing the `node main.js` process and restarting.  Note `meteor build` will completely remove the `codex-blackboard-deploy` directory, so you have to `cd ~/codex-blackboard-deploy` before restarting `node main.js`.

If the VM is restarted, it might be necessary to restart the replication set as well.
The start command is stolen from https://github.com/zodern/meteor-up/blob/master/src/plugins/mongo/assets/mongo-start.sh:
```
$ mongo
MongoDB shell version v3.6.16
connecting to: mongodb://127.0.0.1:27017/?gssapiServiceName=mongodb
...
> rs.initiate({_id: "meteor", members: [{_id: 0, host: "127.0.0.1:27017"}]});
{
	"ok" : 1,
	"operationTime" : Timestamp(1579250368, 1),
	"$clusterTime" : {
		"clusterTime" : Timestamp(1579250368, 1),
		"signature" : {
			"hash" : BinData(0,"AAAAAAAAAAAAAAAAAAAAAAAAAAA="),
			"keyId" : NumberLong(0)
		}
	}
}
> ^D
bye
```

2021 update: The above didn't quite work for me -- I got error messages saying --replSet had to be on the command line.
So: ssh ubuntu@codexian.us (so that you can sudo) and then:
```
$ sudo service mongodb stop
$ sudo mongod --config /etc/mongod.conf --replSet meteor &
```
I'm sure there's a better way to do that, and my 2020 self must have figured it out, but that worked for me.

To start fresh in a new year, just update `private/settings.json` and change `DBNAME` above.

2022 update: see `~codex/ANNUAL-TASKS.txt` for a description of other annual tasks that need to be performed, like renewing letsencrypt certificates.

To reload the server live in production, I alternated between the `~/codex-blackboard-deploy` directory and the `~/codex-blackboard-deploy-next` directory in order to minimize downtime during the changeover.  Assume that the current code is running in `~/codex-blackboard-deploy` and we're going to switch to `~/codex-blackboard-deploy-next`:
```
$ cd ~/codex-blackboard-2020
$ meteor build --directory /home/codex/codex-blackboard-deploy-next
$ ln -s ~/codex-blackboard-2020/private ~/codex-blackboard-deploy-next/bundle/
$ nave use 8.17.0
$ ( cd ~/codex-blackboard-deploy-next/bundle/programs/server && npm install )
$ exit # don't forget to leave the nave environment
```
Then, in the screen session that the current server is running in:
```
^C
$ cd ~/codex-blackboard-deploy-next/bundle/
$ node main.js
```
Note that the `cd` is really important *even if you were to redeploy to the same directory you were running in* since the meteor build command deletes the previous directory, so when you press `^C` you are still sitting in the old directory, even though its unreachable from the rest of the filesystem.  If you naively restart node from there, you will run *the old code* not the new code, which will confuse you greatly as you wonder why your changes "didn't work".