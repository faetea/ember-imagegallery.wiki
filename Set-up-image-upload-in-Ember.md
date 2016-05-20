Of all the ways to handle file uploads with Ember I chose to use an ember-cli file uploader addon called [ember-cli-file-picker](https://github.com/funkensturm/ember-cli-file-picker).  My Ember client sends the file upload to my Rails API which uses the Paperclip Gem to send it to S3.

Install this ember-cli addon into your Ember project repository by running:

`ember install ember-cli-file-picker`

To generate the upload-form component run:

`ember g component upload-form --pod`

This is what I added to the app/components/upload-form/template.hbs that uses the file picker addon:

```
{{#file-picker accept=".jpg,.jpeg,.gif,.png" fileLoaded="fileLoaded" readAs="readAsDataURL"}}
  Drag here or CLICK to upload a file
{{/file-picker}}
{{#if file}}
  Click on preview to choose a different Cover.
{{/if}}

<button {{action 'submit' collection}}>Create Collection</button>
```


I wrote an upload-form component that is being used in my newcollection/template.hbs:

`{{upload-form submit="createCollection" reset="cancelCreate"}}`

In newcollection/route.js I have two actions:

```
createCollection (upload) {
  this.get('store').createRecord('collection', upload).save()
  .then(() => this.transitionTo('collections'));
},

cancelCreate() {
  this.transitionTo('collections');
},
```

Reference
- [mockra_tutorial_ember-s3-file-upload](http://mockra.com/2016/02/13/ember-s3-file-upload)
- [addon_ember-cli-file-picker](https://github.com/funkensturm/ember-cli-file-picker)