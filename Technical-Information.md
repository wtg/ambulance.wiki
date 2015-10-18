# Technical Information

### Adding a new view
* Add a new file to the `public/views directory`, entitled `[view-name].html`.
* Add a new file to the `public/js/controllers` directory, entitlted `[ViewName]Ctrl.js`.
* Add a `<script>` reference to the bottom of `<body>` in `index.html`:
```html
<script src="js/controllers/[ViewName]Ctrl.js"></script>
```
* Add the controller as a dependency by adding `'[ViewName]Ctrl'` to the end of the `dependencies` array in `public/js/app.js`.
* Add the view as a route by adding `'[view-name]'` to the end of the `views` array in `public/js/appRoutes.js`.