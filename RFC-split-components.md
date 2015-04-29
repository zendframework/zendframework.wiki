This is a list of things to do for the split components process.

# Global
- [ ] Create template for CONTRIBUTING.md. Could be like [this proposal](https://gist.github.com/Maks3w/863e30e4b7504593045c/0f5a738cd8f83d12fc3310e1076226757e5ee028)
- [ ] Create template for Travis-CI (travis.yml). Could be like [this proposal](https://gist.github.com/Maks3w/04cfab3312374839529b)
- [ ] Create template for PHP-CS-Fixer (.php_cs)
- [ ] Create template for .gitignore. Could be like [ZF2 .gitignore](https://github.com/zendframework/zf2/blob/master/.gitignore) with `vendor` added (or just only vendor)
- [ ] Create template for .gitattributes. Could be like [ZF2 .gitattributes](https://github.com/zendframework/zf2/blob/master/.gitattributes)
- [ ] Create template for README.md
- [ ] *Discuss if INSTALL.md is needed*
- [ ] Adapt tooling for deploy releases
- [ ] Create template for phpunit.xml.dist (actual one has hardcoded paths)
- [ ] Create template for tests/Bootstrap.php (actual one has hardcoded paths)

# By component
- [ ] Match component repo name with packagist name (without zendframework part)
- [ ] Edit repository URI in packagist UI
- [ ] Move source code to {root}/src
- [ ] Move test code to {root}/test

- [ ] Move composer.json from {root}/src/composer.json to {root}
- [ ] Replace composer.json `homepage` with repo HTTPS URL
- [ ] Replace composer.json `description` if blank
- [ ] Replace path in autoload PSR-4
- [ ] Add PSR-4 autoload-dev directive
- [ ] Replace `self.version` with `~2.5`
- [ ] Add `require-dev`
```json
{
  "fabpot/php-cs-fixer": "~1.0",
  "phpunit/PHPUnit": "~4.0",
  "satooshi/php-coveralls": "dev-master"
}
```
- [ ] Add component specific `require-dev` dependencies
- [ ] Test changes with `% composer validate`

- [ ] Remove old {root}/src/README.md
- [ ] Add new {root}/README.md

- [ ] Remove old {root}/src/CONTRIBUTING.md
- [ ] Add new {root}/CONTRIBUTING.md
- [ ] Add new {root}/test/phpunit.xml.dist
- [ ] Add new {root}/test/Bootstrap.php
- [ ] Copy ZF2 tests/TestConfiguration.php.dist to {root}/test/TestConfiguration.php.dist
- [ ] Remove unrelated switches from test/TestConfiguration.php.dist
- [ ] Copy [LICENSE.txt](https://github.com/zendframework/zf2/blob/master/LICENSE.txt) from ZF2 main repository.
- [ ] Copy [.coveralls.yml](https://github.com/zendframework/zf2/blob/master/.coveralls.yml) from ZF2 main repository.

- [ ] Enable [Travis-CI](https://travis-ci.org/profile/zendframework)
- [ ] Enable [Coveralls.io](https://coveralls.io/repos/new?name=zendframework)
- [ ] Enable GitHub issues. (Repo Settings > Features/Issues)

- [ ] Migrate Issues. [Tool](https://github.com/google/github-issue-mover)
- [ ] Migrate Pull Requests? (patch files)

- [ ] Remove source code from ZF2 main repo
- [ ] Remove test code from ZF2 main repo
- [ ] Remove repo package from `"replace"` section of ZF2 composer.json
- [ ] Add repo package to `"require"` section of ZF2 composer.json. Version constraint `"~2.5"`

- [ ] Turn on tests excluded from TestConfiguration.php for Travis-CI

- [ ] Split zf2-documentation and move specific component documentation to the component repository (code and documentation together). TBD