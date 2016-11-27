# Berry Street Repository Notes

## Publishing

To publish your changes to the http://rhok.berrystreet.org.au/ site:
- Commit/merge all your changes to `master`
- Test `master` :slightly_smiling_face:
- Merge `master` to `prod` (Open Pull Request `base: prod ... compare: master` and merge)
The server will check the `prod` branch every 5 mins and automatically pull and run and changes