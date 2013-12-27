Rename functions in controller related js files, e.g.: `posts.index = () ->` to `window['posts#index'] = (data) ->` and remove `window.posts = {}`. To access `data`, also rename `pjs.your_var` to `data.your_var`.

This was made because of namespace issues in different browsers.

#### Advanced
#### Advanced