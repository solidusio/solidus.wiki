## Rails 5 request specs

Rails 5 changed the syntax for making requests in tests from

```
get :users, {id: '123'}, { user_id: 1 }
```

to

```
get :users, params: { id: '123'}, session: { user_id: 1 }
```

To allow both of these in a test suite side-by-side we make use of the [rails_test_params_backport](https://github.com/zendesk/rails_test_params_backport) gem.

This can be fixed automatically using the [rails5-spec-converter](https://github.com/tjgrathwell/rails5-spec-converter) gem.