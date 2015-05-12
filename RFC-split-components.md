This is a list of things to do for the split components process.

# Global
- [x] Create template for CONTRIBUTING.md. Could be like [this proposal](https://gist.github.com/Maks3w/863e30e4b7504593045c/0f5a738cd8f83d12fc3310e1076226757e5ee028)
- [x] Create template for Travis-CI (travis.yml). Could be like [this proposal](https://gist.github.com/Maks3w/04cfab3312374839529b)
- [x] Create template for PHP-CS-Fixer (.php_cs)
- [x] Create template for .gitignore. Could be like [ZF2 .gitignore](https://github.com/zendframework/zf2/blob/master/.gitignore) with `vendor` added (or just only vendor)
- [x] Create template for .gitattributes. Could be like [ZF2 .gitattributes](https://github.com/zendframework/zf2/blob/master/.gitattributes)
- [x] Create template for README.md
- [ ] *Discuss if INSTALL.md is needed*
- [ ] Adapt tooling for deploy releases
- [x] Create template for phpunit.xml.dist (actual one has hardcoded paths)
- [x] Create template for tests/Bootstrap.php (actual one has hardcoded paths)

# By component
- [ ] Match component repo name with packagist name (without zendframework part)
- [ ] Edit repository URI in packagist UI
- [x] Move source code to {root}/src
- [x] Move test code to {root}/test

- [x] Move composer.json from {root}/src/composer.json to {root}
- [x] Replace composer.json `homepage` with repo HTTPS URL
- [ ] Replace composer.json `description` if blank
- [x] Replace path in autoload PSR-4
- [x] Add PSR-4 autoload-dev directive
- [ ] Replace `self.version` with `~2.5`
- [x] Add `require-dev`
```json
{
  "fabpot/php-cs-fixer": "~1.0",
  "phpunit/PHPUnit": "~4.0",
  "satooshi/php-coveralls": "dev-master"
}
```
- [x] Add component specific `require-dev` dependencies
- [ ] Test changes with `% composer validate`

- [x] Remove old {root}/src/README.md
- [x] Add new {root}/README.md

- [x] Remove old {root}/src/CONTRIBUTING.md
- [x] Add new {root}/CONTRIBUTING.md
- [x] Add new {root}/phpunit.xml.dist
- [x] Add new {root}/test/Bootstrap.php
- [x] Copy ZF2 tests/TestConfiguration.php.dist to {root}/test/TestConfiguration.php.dist
- [x] Remove unrelated switches from test/TestConfiguration.php.dist
- [x] Copy [LICENSE.txt](https://github.com/zendframework/zf2/blob/master/LICENSE.txt) from ZF2 main repository.
- [x] Copy [.coveralls.yml](https://github.com/zendframework/zf2/blob/master/.coveralls.yml) from ZF2 main repository.

- [ ] Enable [Travis-CI](https://travis-ci.org/profile/zendframework)
- [ ] Enable [Coveralls.io](https://coveralls.io/repos/new?name=zendframework)
- [ ] Enable [Packagist](https://packagist.org/) webhook
- [ ] Enable GitHub issues. (Repo Settings > Features/Issues)

- [ ] Migrate Issues. [Tool](https://github.com/google/github-issue-mover)
- [ ] Migrate Pull Requests? (patch files)

- [ ] Remove source code from ZF2 main repo
- [ ] Remove test code from ZF2 main repo
- [ ] Remove repo package from `"replace"` section of ZF2 composer.json
- [ ] Add repo package to `"require"` section of ZF2 composer.json. Version constraint `"~2.5"`

- [ ] Turn on tests excluded from TestConfiguration.php for Travis-CI

- [ ] Split zf2-documentation and move specific component documentation to the component repository (code and documentation together). TBD

## component-split

Most of the work has been done in https://github.com/zendframework/component-split ; features for issue and pull request migration will be added over time.