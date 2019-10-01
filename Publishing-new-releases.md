Update the `version` in `package.json`, then:

```bash
npm run lint
npm run scss
git commit -a
git tag v<version>
git push
git push --tags
npm publish
```