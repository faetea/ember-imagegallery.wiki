Update config/environment.js, to specifying the URL Type.
```
  if (environment === 'production') {
    ENV.API_HOST = 'https://shielded-bayou-70737.herokuapp.com';
    ENV.baseURL = '/';
    ENV.locationType = 'hash';
  }
```

> ENV.locationType has four options (config/environment.js):
> - history, which uses the HTML5 History API; 
> - hash, which uses anchor-based URLs (use Hash for GitHub Pages); 
> - auto, which uses history if supported by the user's browser, and falls back to hash otherwise (This is the default); 
> - none, which doesn't update the URL. 

### Define Custom Host in Adapter

"Without an adapter defined, it's looking for an api folder in your current domain." - [Gary Wilson](http://stackoverflow.com/questions/31458199/ember-js-rest-adapter-sends-request-to-wrong-url)

Add a host to your application adapter

```
import Ember from 'ember';
import ActiveModelAdapter from 'active-model-adapter';
import ENV from 'ember-imagegallery/config/environment';

export default ActiveModelAdapter.extend({
  auth: Ember.inject.service(),
  host: ENV.API_HOST,
});
```

Also, Add a host to your ajax service

```
import Ember from 'ember';
import AjaxService from 'ember-ajax/services/ajax';
import ENV from 'ember-imagegallery/config/environment';

export default AjaxService.extend({
  auth: Ember.inject.service(),
  host: ENV.API_HOST,
});
```

> ember-ajax allows you to specify a host to be used with a request. This is especially helpful so you don't have to continually pass in the host along with the path, makes request() a bit cleaner.  To include a custom host to be used with your requests, you can specify host property on the Ajax Service.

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
- [Ember Guides The-Rest-Adapter](https://guides.emberjs.com/v1.12.0/models/the-rest-adapter/)
- [ember-ajax docs] (https://github.com/ember-cli/ember-ajax)
- [GA-WDI-boston Capstone-Project Issue](https://github.com/ga-wdi-boston/capstone-project/issues/141#issuecomment-211729452)