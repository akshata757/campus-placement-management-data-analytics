# Campus Placement Management With Data Analytics

**Duration:** November 2023 – May 2024

## Description
The Campus Placement Management with Data Analytics project streamlines and optimizes the campus recruitment process. It helps educational institutions manage placements by tracking student profiles, placement activities, company details, and job offers. The system integrates data analytics to produce insights on placement trends, student performance, and company preferences to improve placement strategies.

Key features include student registration, resume management, interview scheduling, placement tracking, and dashboards/visualizations summarizing historical placement data.

## Features
- Student profile and resume management
- Company management (details, job offers, visiting schedules)
- Interview scheduling and status tracking
- Placement tracking and offer history
- Data analytics for trends: placement rates, company preferences, student performance metrics
- Export/Import of data (CSV/SQL dump) for quick setup

## Tech Stack
- Backend: PHP (or specify your backend) / Node / Django (replace if different)
- Database: MySQL / PostgreSQL (update to your DB)
- Frontend: HTML5, CSS3, JavaScript (Bootstrap optional)
- Dev environment: XAMPP / Localhost (or your chosen environment)
- Analytics: basic SQL queries, aggregation, and charts (e.g., Chart.js or Google Charts)

## Local setup (example using XAMPP)
1. Install XAMPP and a text editor (VS Code / Sublime / Notepad++).
2. Copy the project folder into your web root:
   - Windows (XAMPP): `C:\xampp\htdocs\<project-folder-name>`
3. Start Apache and MySQL from the XAMPP control panel.
4. Open phpMyAdmin (`http://localhost/phpmyadmin`) and create a database (e.g., `placement_db`).
5. Import the provided SQL dump (if present) or run the schema SQL file to create required tables.
6. Update DB connection settings in the config file (e.g., `config.php`) with your DB name, user (`root`), and password (often blank for XAMPP).
7. Visit: `http://localhost/<project-folder-name>` to run the application.

## Folder structure (preview)
```
placement/
├── node_modules/
│   ├── .bin/
│   │   ├── color-support
│   │   ├── color-support.cmd
│   │   ├── color-support.ps1
│   │   ├── ejs
│   │   ├── ejs.cmd
│   │   ├── ejs.ps1
│   │   ├── jake
│   │   ├── jake.cmd
│   │   ├── jake.ps1
│   │   ├── mime
│   │   ├── mime.cmd
│   │   ├── mime.ps1
│   │   ├── mkdirp
│   │   ├── mkdirp.cmd
│   │   ├── mkdirp.ps1
│   │   ├── node
│   │   ├── node-pre-gyp
│   │   ├── node-pre-gyp.cmd
│   │   ├── node-pre-gyp.ps1
│   │   ├── node.cmd
│   │   ├── node.ps1
│   │   ├── nopt
│   │   ├── nopt.cmd
│   │   ├── nopt.ps1
│   │   ├── rimraf
│   │   ├── rimraf.cmd
│   │   ├── rimraf.ps1
│   │   ├── semver
│   │   ├── semver.cmd
│   │   └── semver.ps1
│   ├── @mapbox/
│   │   └── node-pre-gyp/
│   ├── abbrev/
│   │   ├── abbrev.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── accepts/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── agent-base/
│   │   ├── dist/
│   │   ├── node_modules/
│   │   ├── src/
│   │   ├── package.json
│   │   └── README.md
│   ├── ansi-regex/
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── license
│   │   ├── package.json
│   │   └── readme.md
│   ├── ansi-styles/
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── license
│   │   ├── package.json
│   │   └── readme.md
│   ├── aproba/
│   │   ├── CHANGELOG.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── are-we-there-yet/
│   │   ├── lib/
│   │   ├── LICENSE.md
│   │   ├── package.json
│   │   └── README.md
│   ├── array-flatten/
│   │   ├── array-flatten.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── async/
│   │   ├── dist/
│   │   ├── internal/
│   │   ├── all.js
│   │   ├── allLimit.js
│   │   ├── allSeries.js
│   │   ├── any.js
│   │   ├── anyLimit.js
│   │   ├── anySeries.js
│   │   ├── apply.js
│   │   ├── applyEach.js
│   │   ├── applyEachSeries.js
│   │   ├── asyncify.js
│   │   ├── auto.js
│   │   ├── autoInject.js
│   │   ├── bower.json
│   │   ├── cargo.js
│   │   ├── cargoQueue.js
│   │   ├── CHANGELOG.md
│   │   ├── compose.js
│   │   ├── concat.js
│   │   ├── concatLimit.js
│   │   ├── concatSeries.js
│   │   ├── constant.js
│   │   ├── detect.js
│   │   ├── detectLimit.js
│   │   ├── detectSeries.js
│   │   ├── dir.js
│   │   ├── doDuring.js
│   │   ├── doUntil.js
│   │   ├── doWhilst.js
│   │   ├── during.js
│   │   ├── each.js
│   │   ├── eachLimit.js
│   │   ├── eachOf.js
│   │   ├── eachOfLimit.js
│   │   ├── eachOfSeries.js
│   │   ├── eachSeries.js
│   │   ├── ensureAsync.js
│   │   ├── every.js
│   │   ├── everyLimit.js
│   │   ├── everySeries.js
│   │   ├── filter.js
│   │   ├── filterLimit.js
│   │   ├── filterSeries.js
│   │   ├── find.js
│   │   ├── findLimit.js
│   │   ├── findSeries.js
│   │   ├── flatMap.js
│   │   ├── flatMapLimit.js
│   │   ├── flatMapSeries.js
│   │   ├── foldl.js
│   │   ├── foldr.js
│   │   ├── forEach.js
│   │   ├── forEachLimit.js
│   │   ├── forEachOf.js
│   │   ├── forEachOfLimit.js
│   │   ├── forEachOfSeries.js
│   │   ├── forEachSeries.js
│   │   ├── forever.js
│   │   ├── groupBy.js
│   │   ├── groupByLimit.js
│   │   ├── groupBySeries.js
│   │   ├── index.js
│   │   ├── inject.js
│   │   ├── LICENSE
│   │   ├── log.js
│   │   ├── map.js
│   │   ├── mapLimit.js
│   │   ├── mapSeries.js
│   │   ├── mapValues.js
│   │   ├── mapValuesLimit.js
│   │   ├── mapValuesSeries.js
│   │   ├── memoize.js
│   │   ├── nextTick.js
│   │   ├── package.json
│   │   ├── parallel.js
│   │   ├── parallelLimit.js
│   │   ├── priorityQueue.js
│   │   ├── queue.js
│   │   ├── race.js
│   │   ├── README.md
│   │   ├── reduce.js
│   │   ├── reduceRight.js
│   │   ├── reflect.js
│   │   ├── reflectAll.js
│   │   ├── reject.js
│   │   ├── rejectLimit.js
│   │   ├── rejectSeries.js
│   │   ├── retry.js
│   │   ├── retryable.js
│   │   ├── select.js
│   │   ├── selectLimit.js
│   │   ├── selectSeries.js
│   │   ├── seq.js
│   │   ├── series.js
│   │   ├── setImmediate.js
│   │   ├── some.js
│   │   ├── someLimit.js
│   │   ├── someSeries.js
│   │   ├── sortBy.js
│   │   ├── timeout.js
│   │   ├── times.js
│   │   ├── timesLimit.js
│   │   ├── timesSeries.js
│   │   ├── transform.js
│   │   ├── tryEach.js
│   │   ├── unmemoize.js
│   │   ├── until.js
│   │   ├── waterfall.js
│   │   ├── whilst.js
│   │   └── wrapSync.js
│   ├── balanced-match/
│   │   ├── .github/
│   │   ├── index.js
│   │   ├── LICENSE.md
│   │   ├── package.json
│   │   └── README.md
│   ├── bcrypt/
│   │   ├── .github/
│   │   ├── examples/
│   │   ├── lib/
│   │   ├── src/
│   │   ├── test/
│   │   ├── .editorconfig
│   │   ├── .travis.yml
│   │   ├── appveyor.yml
│   │   ├── bcrypt.js
│   │   ├── binding.gyp
│   │   ├── CHANGELOG.md
│   │   ├── ISSUE_TEMPLATE.md
│   │   ├── LICENSE
│   │   ├── Makefile
│   │   ├── package.json
│   │   ├── promises.js
│   │   ├── README.md
│   │   ├── SECURITY.md
│   │   └── test-docker.sh
│   ├── bignumber.js/
│   │   ├── doc/
│   │   ├── bignumber.d.ts
│   │   ├── bignumber.js
│   │   ├── bignumber.min.js
│   │   ├── bignumber.min.js.map
│   │   ├── bignumber.mjs
│   │   ├── CHANGELOG.md
│   │   ├── LICENCE
│   │   ├── package.json
│   │   └── README.md
│   ├── body-parser/
│   │   ├── lib/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── SECURITY.md
│   ├── brace-expansion/
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── bytes/
│   │   ├── History.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── Readme.md
│   ├── call-bind/
│   │   ├── .github/
│   │   ├── test/
│   │   ├── .eslintignore
│   │   ├── .eslintrc
│   │   ├── .nycrc
│   │   ├── callBound.js
│   │   ├── CHANGELOG.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── chalk/
│   │   ├── source/
│   │   ├── index.d.ts
│   │   ├── license
│   │   ├── package.json
│   │   └── readme.md
│   ├── chownr/
│   │   ├── chownr.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── color-convert/
│   │   ├── CHANGELOG.md
│   │   ├── conversions.js
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── route.js
│   ├── color-name/
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── color-support/
│   │   ├── bin.js
│   │   ├── browser.js
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── concat-map/
│   │   ├── example/
│   │   ├── test/
│   │   ├── .travis.yml
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.markdown
│   ├── console-control-strings/
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── README.md~
│   ├── content-disposition/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── content-type/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── cookie/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── SECURITY.md
│   ├── cookie-signature/
│   │   ├── .npmignore
│   │   ├── History.md
│   │   ├── index.js
│   │   ├── package.json
│   │   └── Readme.md
│   ├── core-util-is/
│   │   ├── lib/
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── debug/
│   │   ├── src/
│   │   ├── .coveralls.yml
│   │   ├── .eslintrc
│   │   ├── .npmignore
│   │   ├── .travis.yml
│   │   ├── CHANGELOG.md
│   │   ├── component.json
│   │   ├── karma.conf.js
│   │   ├── LICENSE
│   │   ├── Makefile
│   │   ├── node.js
│   │   ├── package.json
│   │   └── README.md
│   ├── define-data-property/
│   │   ├── .github/
│   │   ├── test/
│   │   ├── .eslintrc
│   │   ├── .nycrc
│   │   ├── CHANGELOG.md
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── tsconfig.json
│   ├── delegates/
│   │   ├── test/
│   │   ├── .npmignore
│   │   ├── History.md
│   │   ├── index.js
│   │   ├── License
│   │   ├── Makefile
│   │   ├── package.json
│   │   └── Readme.md
│   ├── denque/
│   │   ├── CHANGELOG.md
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── depd/
│   │   ├── lib/
│   │   ├── History.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── Readme.md
│   ├── destroy/
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── detect-libc/
│   │   ├── lib/
│   │   ├── index.d.ts
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── ee-first/
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── ejs/
│   │   ├── bin/
│   │   ├── lib/
│   │   ├── ejs.js
│   │   ├── ejs.min.js
│   │   ├── jakefile.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── usage.txt
│   ├── emoji-regex/
│   │   ├── es2015/
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── LICENSE-MIT.txt
│   │   ├── package.json
│   │   ├── README.md
│   │   └── text.js
│   ├── encodeurl/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── es-define-property/
│   │   ├── .github/
│   │   ├── test/
│   │   ├── .eslintrc
│   │   ├── .nycrc
│   │   ├── CHANGELOG.md
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── tsconfig.json
│   ├── es-errors/
│   │   ├── .github/
│   │   ├── test/
│   │   ├── .eslintrc
│   │   ├── CHANGELOG.md
│   │   ├── eval.d.ts
│   │   ├── eval.js
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── range.d.ts
│   │   ├── range.js
│   │   ├── README.md
│   │   ├── ref.d.ts
│   │   ├── ref.js
│   │   ├── syntax.d.ts
│   │   ├── syntax.js
│   │   ├── tsconfig.json
│   │   ├── type.d.ts
│   │   ├── type.js
│   │   ├── uri.d.ts
│   │   └── uri.js
│   ├── escape-html/
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── Readme.md
│   ├── etag/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── express/
│   │   ├── lib/
│   │   ├── History.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── Readme.md
│   ├── express-session/
│   │   ├── node_modules/
│   │   ├── session/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── filelist/
│   │   ├── node_modules/
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── jakefile.js
│   │   ├── package.json
│   │   └── README.md
│   ├── finalhandler/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── SECURITY.md
│   ├── forwarded/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── fresh/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── fs-minipass/
│   │   ├── node_modules/
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── fs.realpath/
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── old.js
│   │   ├── package.json
│   │   └── README.md
│   ├── function-bind/
│   │   ├── .github/
│   │   ├── test/
│   │   ├── .eslintrc
│   │   ├── .nycrc
│   │   ├── CHANGELOG.md
│   │   ├── implementation.js
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── gauge/
│   │   ├── base-theme.js
│   │   ├── CHANGELOG.md
│   │   ├── error.js
│   │   ├── has-color.js
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── plumbing.js
│   │   ├── process.js
│   │   ├── progress-bar.js
│   │   ├── README.md
│   │   ├── render-template.js
│   │   ├── set-immediate.js
│   │   ├── set-interval.js
│   │   ├── spin.js
│   │   ├── template-item.js
│   │   ├── theme-set.js
│   │   ├── themes.js
│   │   └── wide-truncate.js
│   ├── generate-function/
│   │   ├── .travis.yml
│   │   ├── example.js
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── test.js
│   ├── get-intrinsic/
│   │   ├── .github/
│   │   ├── test/
│   │   ├── .eslintrc
│   │   ├── .nycrc
│   │   ├── CHANGELOG.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── glob/
│   │   ├── common.js
│   │   ├── glob.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── sync.js
│   ├── gopd/
│   │   ├── .github/
│   │   ├── test/
│   │   ├── .eslintrc
│   │   ├── CHANGELOG.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── has-flag/
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── license
│   │   ├── package.json
│   │   └── readme.md
│   ├── has-property-descriptors/
│   │   ├── .github/
│   │   ├── test/
│   │   ├── .eslintrc
│   │   ├── .nycrc
│   │   ├── CHANGELOG.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── has-proto/
│   │   ├── .github/
│   │   ├── test/
│   │   ├── .eslintrc
│   │   ├── CHANGELOG.md
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── tsconfig.json
│   ├── has-symbols/
│   │   ├── .github/
│   │   ├── test/
│   │   ├── .eslintrc
│   │   ├── .nycrc
│   │   ├── CHANGELOG.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── shams.js
│   ├── has-unicode/
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── hasown/
│   │   ├── .github/
│   │   ├── .eslintrc
│   │   ├── .nycrc
│   │   ├── CHANGELOG.md
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── tsconfig.json
│   ├── http-errors/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── https-proxy-agent/
│   │   ├── dist/
│   │   ├── node_modules/
│   │   ├── package.json
│   │   └── README.md
│   ├── iconv-lite/
│   │   ├── encodings/
│   │   ├── lib/
│   │   ├── Changelog.md
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── inflight/
│   │   ├── inflight.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── inherits/
│   │   ├── inherits.js
│   │   ├── inherits_browser.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── ipaddr.js/
│   │   ├── lib/
│   │   ├── ipaddr.min.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── is-fullwidth-code-point/
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── license
│   │   ├── package.json
│   │   └── readme.md
│   ├── is-property/
│   │   ├── .npmignore
│   │   ├── is-property.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── isarray/
│   │   ├── .npmignore
│   │   ├── .travis.yml
│   │   ├── component.json
│   │   ├── index.js
│   │   ├── Makefile
│   │   ├── package.json
│   │   ├── README.md
│   │   └── test.js
│   ├── jake/
│   │   ├── bin/
│   │   ├── lib/
│   │   ├── test/
│   │   ├── jakefile.js
│   │   ├── Makefile
│   │   ├── package.json
│   │   ├── README.md
│   │   └── usage.txt
│   ├── long/
│   │   ├── umd/
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── lru-cache/
│   │   ├── dist/
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── make-dir/
│   │   ├── node_modules/
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── license
│   │   ├── package.json
│   │   └── readme.md
│   ├── media-typer/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── merge-descriptors/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── methods/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── mime/
│   │   ├── src/
│   │   ├── .npmignore
│   │   ├── CHANGELOG.md
│   │   ├── cli.js
│   │   ├── LICENSE
│   │   ├── mime.js
│   │   ├── package.json
│   │   ├── README.md
│   │   └── types.json
│   ├── mime-db/
│   │   ├── db.json
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── mime-types/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── minimatch/
│   │   ├── LICENSE
│   │   ├── minimatch.js
│   │   ├── package.json
│   │   └── README.md
│   ├── minipass/
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── index.mjs
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── minizlib/
│   │   ├── node_modules/
│   │   ├── constants.js
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── mkdirp/
│   │   ├── bin/
│   │   ├── lib/
│   │   ├── CHANGELOG.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── readme.markdown
│   ├── ms/
│   │   ├── index.js
│   │   ├── license.md
│   │   ├── package.json
│   │   └── readme.md
│   ├── mysql/
│   │   ├── lib/
│   │   ├── node_modules/
│   │   ├── Changes.md
│   │   ├── index.js
│   │   ├── License
│   │   ├── package.json
│   │   └── Readme.md
│   ├── mysql2/
│   │   ├── lib/
│   │   ├── node_modules/
│   │   ├── typings/
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── License
│   │   ├── package.json
│   │   ├── promise.d.ts
│   │   ├── promise.js
│   │   └── README.md
│   ├── named-placeholders/
│   │   ├── node_modules/
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── negotiator/
│   │   ├── lib/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── node/
│   │   ├── bin/
│   │   ├── node_modules/
│   │   ├── installArchSpecificPackage.js
│   │   ├── package.json
│   │   └── README.md
│   ├── node-addon-api/
│   │   ├── tools/
│   │   ├── common.gypi
│   │   ├── except.gypi
│   │   ├── index.js
│   │   ├── LICENSE.md
│   │   ├── napi-inl.deprecated.h
│   │   ├── napi-inl.h
│   │   ├── napi.h
│   │   ├── node_api.gyp
│   │   ├── noexcept.gypi
│   │   ├── nothing.c
│   │   ├── package-support.json
│   │   ├── package.json
│   │   └── README.md
│   ├── node-bin-setup/
│   │   ├── .github/
│   │   ├── index.js
│   │   └── package.json
│   ├── node-fetch/
│   │   ├── lib/
│   │   ├── browser.js
│   │   ├── LICENSE.md
│   │   ├── package.json
│   │   └── README.md
│   ├── nodemailer/
│   │   ├── lib/
│   │   ├── .gitattributes
│   │   ├── .ncurc.js
│   │   ├── .prettierrc.js
│   │   ├── CHANGELOG.md
│   │   ├── CODE_OF_CONDUCT.md
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── SECURITY.txt
│   ├── nopt/
│   │   ├── bin/
│   │   ├── lib/
│   │   ├── CHANGELOG.md
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── npmlog/
│   │   ├── LICENSE
│   │   ├── log.js
│   │   ├── package.json
│   │   └── README.md
│   ├── object-assign/
│   │   ├── index.js
│   │   ├── license
│   │   ├── package.json
│   │   └── readme.md
│   ├── object-inspect/
│   │   ├── .github/
│   │   ├── example/
│   │   ├── test/
│   │   ├── .eslintrc
│   │   ├── .nycrc
│   │   ├── CHANGELOG.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package-support.json
│   │   ├── package.json
│   │   ├── readme.markdown
│   │   ├── test-core-js.js
│   │   └── util.inspect.js
│   ├── on-finished/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── on-headers/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── once/
│   │   ├── LICENSE
│   │   ├── once.js
│   │   ├── package.json
│   │   └── README.md
│   ├── parseurl/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── passport/
│   │   ├── etc/
│   │   ├── lib/
│   │   ├── sponsors/
│   │   ├── CHANGELOG.md
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── passport-local/
│   │   ├── lib/
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── passport-strategy/
│   │   ├── lib/
│   │   ├── .jshintrc
│   │   ├── .travis.yml
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── path-is-absolute/
│   │   ├── index.js
│   │   ├── license
│   │   ├── package.json
│   │   └── readme.md
│   ├── path-to-regexp/
│   │   ├── History.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── Readme.md
│   ├── pause/
│   │   ├── .npmignore
│   │   ├── History.md
│   │   ├── index.js
│   │   ├── Makefile
│   │   ├── package.json
│   │   └── Readme.md
│   ├── process-nextick-args/
│   │   ├── index.js
│   │   ├── license.md
│   │   ├── package.json
│   │   └── readme.md
│   ├── proxy-addr/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── qs/
│   │   ├── .github/
│   │   ├── dist/
│   │   ├── lib/
│   │   ├── test/
│   │   ├── .editorconfig
│   │   ├── .eslintrc
│   │   ├── .nycrc
│   │   ├── CHANGELOG.md
│   │   ├── LICENSE.md
│   │   ├── package.json
│   │   └── README.md
│   ├── random-bytes/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── range-parser/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── raw-body/
│   │   ├── HISTORY.md
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── SECURITY.md
│   ├── readable-stream/
│   │   ├── lib/
│   │   ├── CONTRIBUTING.md
│   │   ├── errors-browser.js
│   │   ├── errors.js
│   │   ├── experimentalWarning.js
│   │   ├── GOVERNANCE.md
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── readable-browser.js
│   │   ├── readable.js
│   │   └── README.md
│   ├── rimraf/
│   │   ├── bin.js
│   │   ├── CHANGELOG.md
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── rimraf.js
│   ├── safe-buffer/
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── safer-buffer/
│   │   ├── dangerous.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── Porting-Buffer.md
│   │   ├── Readme.md
│   │   ├── safer.js
│   │   └── tests.js
│   ├── semver/
│   │   ├── bin/
│   │   ├── classes/
│   │   ├── functions/
│   │   ├── internal/
│   │   ├── node_modules/
│   │   ├── ranges/
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── preload.js
│   │   ├── range.bnf
│   │   └── README.md
│   ├── send/
│   │   ├── node_modules/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── SECURITY.md
│   ├── seq-queue/
│   │   ├── lib/
│   │   ├── test/
│   │   ├── .jshintrc
│   │   ├── .npmignore
│   │   ├── AUTHORS
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── Makefile
│   │   ├── package.json
│   │   └── README.md
│   ├── serve-static/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── set-blocking/
│   │   ├── CHANGELOG.md
│   │   ├── index.js
│   │   ├── LICENSE.txt
│   │   ├── package.json
│   │   └── README.md
│   ├── set-function-length/
│   │   ├── .github/
│   │   ├── .eslintrc
│   │   ├── .nycrc
│   │   ├── CHANGELOG.md
│   │   ├── env.d.ts
│   │   ├── env.js
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── tsconfig.json
│   ├── setprototypeof/
│   │   ├── test/
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── side-channel/
│   │   ├── .github/
│   │   ├── test/
│   │   ├── .editorconfig
│   │   ├── .eslintrc
│   │   ├── .nycrc
│   │   ├── CHANGELOG.md
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── tsconfig.json
│   ├── signal-exit/
│   │   ├── index.js
│   │   ├── LICENSE.txt
│   │   ├── package.json
│   │   ├── README.md
│   │   └── signals.js
│   ├── sqlstring/
│   │   ├── lib/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── statuses/
│   │   ├── codes.json
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── string-width/
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── license
│   │   ├── package.json
│   │   └── readme.md
│   ├── string_decoder/
│   │   ├── lib/
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── strip-ansi/
│   │   ├── index.d.ts
│   │   ├── index.js
│   │   ├── license
│   │   ├── package.json
│   │   └── readme.md
│   ├── supports-color/
│   │   ├── browser.js
│   │   ├── index.js
│   │   ├── license
│   │   ├── package.json
│   │   └── readme.md
│   ├── tar/
│   │   ├── lib/
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── toidentifier/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── tr46/
│   │   ├── lib/
│   │   ├── .npmignore
│   │   ├── index.js
│   │   └── package.json
│   ├── type-is/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── uid-safe/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── unpipe/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── util-deprecate/
│   │   ├── browser.js
│   │   ├── History.md
│   │   ├── LICENSE
│   │   ├── node.js
│   │   ├── package.json
│   │   └── README.md
│   ├── utils-merge/
│   │   ├── .npmignore
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── vary/
│   │   ├── HISTORY.md
│   │   ├── index.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── webidl-conversions/
│   │   ├── lib/
│   │   ├── LICENSE.md
│   │   ├── package.json
│   │   └── README.md
│   ├── whatwg-url/
│   │   ├── lib/
│   │   ├── LICENSE.txt
│   │   ├── package.json
│   │   └── README.md
│   ├── wide-align/
│   │   ├── align.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   └── README.md
│   ├── wrappy/
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── wrappy.js
│   ├── yallist/
│   │   ├── iterator.js
│   │   ├── LICENSE
│   │   ├── package.json
│   │   ├── README.md
│   │   └── yallist.js
│   └── .package-lock.json
├── public/
│   └── home.html
├── src/
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── interviewerController.js
│   │   └── studentController.js
│   ├── models/
│   │   ├── Interviewer.js
│   │   ├── Student.js
│   │   └── User.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── home.ejs
│   │   ├── interviewer.js
│   │   └── student.js
│   ├── views/
│   │   ├── about.ejs
│   │   ├── admin_navigation.ejs
│   │   ├── apply.ejs
│   │   ├── applyInterview_create.ejs
│   │   ├── applyInterview_delete.ejs
│   │   ├── applyInterview_read.ejs
│   │   ├── applyInterview_read_interviewer.ejs
│   │   ├── applyInterview_update.ejs
│   │   ├── company_create.ejs
│   │   ├── company_read.ejs
│   │   ├── company_update.ejs
│   │   ├── current_student_create.ejs
│   │   ├── current_student_delete.ejs
│   │   ├── current_student_read.ejs
│   │   ├── current_student_update.ejs
│   │   ├── datag.ejs
│   │   ├── department_create.ejs
│   │   ├── department_read.ejs
│   │   ├── department_update.ejs
│   │   ├── education_create.ejs
│   │   ├── education_read.ejs
│   │   ├── education_update.ejs
│   │   ├── Employment_create.ejs
│   │   ├── Employment_read.ejs
│   │   ├── Employment_update.ejs
│   │   ├── h.jpg
│   │   ├── homepage.ejs
│   │   ├── interview_create.ejs
│   │   ├── interview_read.ejs
│   │   ├── interview_update.ejs
│   │   ├── interviewer_create.ejs
│   │   ├── interviewer_delete.ejs
│   │   ├── interviewer_navigation.ejs
│   │   ├── interviewer_read.ejs
│   │   ├── interviewer_update.ejs
│   │   ├── login_form.ejs
│   │   ├── previous_year_Students_create.ejs
│   │   ├── Previous_year_Students_delete.ejs
│   │   ├── Previous_year_Students_read.ejs
│   │   ├── Previous_year_Students_update.ejs
│   │   ├── registration_form.ejs
│   │   ├── send_email.ejs
│   │   ├── student_navigation.ejs
│   │   ├── students_eligible.ejs
│   │   └── xstudents_read.ejs
│   ├── requirements.txt
│   ├── server.js
│   └── server1.js
├── package-lock.json
├── package.json
├── placement.sql
└── requirements.txt
```

## Notes
- The analytics module uses aggregated SQL queries; adding a dashboard with Chart.js or Google Charts improves visuals.
- Remove hard-coded credentials before publishing. Use environment or config files and add them to `.gitignore`.

---
If you want, I can tailor this README to exactly match your project's stack and filenames—tell me the main backend file (e.g., `app.php` or `index.php`) and the DB dump filename if available.
