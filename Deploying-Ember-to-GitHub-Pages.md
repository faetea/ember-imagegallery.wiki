Update config/environment.js, to specifying the URL Type.

```
if (environment === 'production') {
  ENV.API_HOST = 'https://shielded-bayou-70737.herokuapp.com/';
  ENV.baseURL = '/';
  ENV.locationType = 'hash';
}
```

or another example:

```
if (environment === 'production') {
  ENV.host = 'https://earth-wars-api.herokuapp.com';
  ENV.baseURL = '/earthwars/';
  ENV.locationType = 'hash';
}
```

> ENV.locationType has four options (config/environment.js):
> - history, which uses the HTML5 History API; 
> - hash, which uses anchor-based URLs (use Hash for GitHub Pages); 
> - auto, which uses history if supported by the user's browser, and falls back to hash otherwise (This is the default); 
> - none, which doesn't update the URL. 

1. Create a gh-pages branch locally and check it out.

1. Remove /dist from `.gitignore` and commit.

1. Run `ember build --environment=production`, add dist, and commit.

1. Use `git subtree push --prefix dist origin gh-pages` to create a new gh-pages branch on GitHub composed only of the dist directory.

```
$ ember build --environment=production
version: 2.4.2
Built project successfully. Stored in "dist/".
```

```
$ git subtree push --prefix dist origin gh-pages
git push using:  origin gh-pages
Counting objects: 31, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (29/29), done.
Writing objects: 100% (31/31), 1.76 MiB | 1.46 MiB/s, done.
Total 31 (delta 2), reused 3 (delta 0)
To git@github.com:faetea/ember-imagegallery.git
 * [new branch]      4c7be58d2ff5638ea9651214e25b90c730ecca60 -> gh-pages
```

## Define Custom Host in Adapter

"Without an adapter defined, it's looking for an api folder in your current domain." - [Gary Wilson](http://stackoverflow.com/questions/31458199/ember-js-rest-adapter-sends-request-to-wrong-url)

#### Add a host to your application adapter

```
import config from '../config/environment';
host: 'https://earth-wars-api.herokuapp.com',
ENV.API_HOST = 'https://shielded-bayou-70737.herokuapp.com/';
```

> An adapter can target other hosts by setting the host property.

> ```
> //app/adapters/application.js

> export default DS.RESTAdapter.extend({
>   host: 'https://api.example.com'
> });
> ```

#### Add a host to your ajax service

```
host: 'https://earth-wars-api.herokuapp.com',
ENV.API_HOST = 'https://shielded-bayou-70737.herokuapp.com/';
```

> ember-ajax allows you to specify a host to be used with a request. This is especially helpful so you don't have to continually pass in the host along with the path, makes request() a bit cleaner.

> To include a custom host to be used with your requests, you can specify host property on the Ajax Service.

> ```
> // app/services/ajax.js

> import Ember from 'ember';
> import AjaxService from 'ember-ajax/services/ajax';

> export default AjaxService.extend({
>   host: 'http://api.example.com'
> });
> ```

> That allows you to only have to make a call to request() as such:

> ```
> // GET http://api.example.com/users/me
> request('/users/me')
> ```

> You can even leave off the forward slash if you'd like:

> ```
> // GET http://api.example.com/users/me
> request('users/me')
> ```

Referenced From:
- [Emberjs Guides Configuring-Ember](https://guides.emberjs.com/v2.4.0/configuring-ember/specifying-url-type/)
- [ember-cli-apps-on-github-pages](http://osxi.github.io/ember/github/git/2015/09/22/ember-cli-apps-on-github-pages.html)
- [Deploying Ember Apps based on the GA's ember-template to gh-pages](https://gist.github.com/MattB-GA-Boston/b0ca9eb9e8ccccae421666984bd83548)
- [Deploying a subfolder to gh-pages](https://gist.github.com/cobyism/4730490)
- [Ember Guides](https://guides.emberjs.com/v1.12.0/models/the-rest-adapter/)
- [ember-ajax docs] (https://github.com/ember-cli/ember-ajax)