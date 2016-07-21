1. Write release notes and assign github tag
2. Increase version number

  ```bash
  $ npm version minor
  ```
3. Push code to github and push tags

  ```bash
  $ git push github master
  $ git push --tags github
  ```

4. Publish release notes in github
5. Publish npm package

  ```bash
  $ npm login
  Username: your_npm_username
  Password:
  Email: (this IS public) your_email@example.com
  $ npm publish
  ```