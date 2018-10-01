Update the `version` in `package.json`, then:

```bash
npm run fix
git commit -a
git tag v<version>
git push
git push --tags
npm publish
```