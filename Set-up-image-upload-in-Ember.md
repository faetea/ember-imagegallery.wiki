Of all the ways to handle file uploads with Ember I chose to use an ember-cli file uploader addon called [ember-cli-file-picker](https://github.com/funkensturm/ember-cli-file-picker).  My Ember client sends the file upload to my Rails API which uses the Paperclip Gem to send it to S3.

Before going through the steps below, first set up your Back-End with S3.

## ember-cli-file-picker

Install this ember-cli addon into your Ember project repository by running:

`ember install ember-cli-file-picker`

To generate the upload-form component run:

`ember g component upload-form --pod`

To use the addon, we need to add a file-picker expression to the app/components/upload-form/template.hbs  
Mine looks like this.  I added the {{if file}} expression to give more instructions to the user, but it is not required:

```
{{#file-picker accept=".jpg,.jpeg,.gif,.png" fileLoaded="fileLoaded" readAs="readAsDataURL"}}
  Drag here or CLICK to upload a file
{{/file-picker}}
{{#if file}}
  Click on preview to choose a different Cover.
{{/if}}

<button {{action 'submit' collection}}>Create Collection</button>
```

In the file-picker expression, we were passing a fileLoaded action.  Next, we need to define that action in the upload-form/component.js  This is what my app/components/upload-form/component.js looks like:

```
import Ember from 'ember';
const { set } = Ember;

export default Ember.Component.extend({
  upload: {},

  actions: {
    fileLoaded (file) {
      set(this, 'file', file);
      this.set('upload.cover', file.data);
    },

    submit () {
      this.sendAction('submit', this.get('upload'));
    },

    reset () {
      this.sendAction('reset');
    },

  }
});
```

Now that I have written the upload-form component, I wrote an handlebars expression in my newcollection/template.hbs to use it:

`{{upload-form submit="createCollection" reset="cancelCreate"}}`

My newcollection/route.js has two actions:

```
createCollection (upload) {
  this.get('store').createRecord('collection', upload).save()
  .then(() => this.transitionTo('collections'));
},

cancelCreate() {
  this.transitionTo('collections');
},
```

Referenced:
- [addon_ember-cli-file-picker](https://github.com/funkensturm/ember-cli-file-picker)
- [mockra_tutorial_ember-s3-file-upload](http://mockra.com/2016/02/13/ember-s3-file-upload)

Other interesting Resources:
- [timm.io file-input-component-for-emberjs](http://www.timm.io/2015/02/23/file-input-component-for-emberjs.html)
- [ember-drag-drop-file-upload-the-rightish-way/](https://webcloud.info/blog/2015/03/09/ember-drag-drop-file-upload-the-rightish-way/)
- [baruch.lubinsky emberuploads3/](http://baruch.lubinsky.co.za/post/2014/09/emberuploads3/)