deploy blockbuilder-search changes on a blockbuilder server

ssh into your blockbuilder server

```bash
cd blockbuilder/node_modules/blockbuilder-search/public

# download the latest blockbuilder-search bundle from github
# do this rather than install from npm 
# since only enjalot has npm publish abilities right now
# risk: a fresh npm install will overwrite this manual download
curl -O https://raw.githubusercontent.com/enjalot/blockbuilder-search/master/public/bundle.js

# build blockbuilder itself again
# not sure if this is necessary
cd /home/ubuntu/blockbuilder
npm run buildProd

# restart the linux service that runs blockbuilder
sudo systemctl restart blockbuilder
```

then visit https://blockbuilder.org/search and verify that your changes appear