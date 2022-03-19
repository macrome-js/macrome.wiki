Here are some ideas about things you could use macrome to do:

## Create a directory index:
```js
const {basename} = require('path');
const {map, join, str, execPipe} = require('iter-tools');

module.exports = {
  include: ['routes/*.js'],
  reduce(api, mappings) {
    api.write('routes/index.js', execPipe(
      mappings.keys(),
      map(path => `export {default as ${basename(path, '.js')} from '${basename(path)}';`),
      join('\n'),
      str
    ));
  }
}
```