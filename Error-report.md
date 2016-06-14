### * Cannot find module 'mongodb/node_modules/bson'

On Linux:
```
sudo apt-get update
sudo apt-get install build-essential
```
On OSX:
```
xcode-select --install
```
..then:
```
npm install -g node-gyp 
cd /to/you/project
rm -rf node_modules
npm install
```

### * no such file or directory, open 'key/key.pem'

It takes if the ssl key is not set.