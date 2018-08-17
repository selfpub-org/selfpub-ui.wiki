Checklist for update version library
1. Update CHANGELOG.md
2. Add git tag like `v1.1.0`
3. Commit and push version in master
4. Update hosted storybook
```shel
$ yarn "deploy-storybook"
```
5. Push new version library at npm
```shel
$  npm publish --access public --otp <CURENT_2FA_PASSWORD>
```
