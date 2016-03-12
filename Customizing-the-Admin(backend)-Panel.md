To customize the Admin panel with your own custom css you will need to create this file located in your current Rails app.

`app/assets/stylesheets/spree/backend/globals/_variables_override.scss`

You can find the variables that you can modify [here](https://github.com/solidusio/solidus/blob/master/backend/app/assets/stylesheets/spree/backend/globals/_variables.scss)

You can also add a custom color scheme already included with backend by adding this to your `_variables_override.scss`

```css
@import 'spree/backend/themes/blue_steel/globals/_variables_override';
```