Welcome to the minos wiki!

# Development workflow

To enable simultaneous local development of MINOS and the SSTK library dependency, edit the `sstk` dependency entry in `minos/server/package.json` to be: `"sstk": "file:~/code/sstk"` (or an equivalent path to local repository with sstk).  After making any changes to sstk code, remember to run:
```bash
cd minos/server
rm -rf node_modiles
npm install
```
to rebuild the sstk library.