Part of blogging is to customize your blog to have personality. *YOUR* personality. So here's a tutorial to show you how you can customize ecrire to look the way you want it to.

### Create your new blog

Themes are located in the `themes/` folder. Every folder that lives in `themes/` are themes. Ecrire comes with a default theme named `default`. That theme's goal is to welcome you to using Ecrire. Because it's tracked via git, you don't want to modify it as it would become cumbersome for you to keep your blog updated. 

What you want to do is **copy the default theme and rename it to whatever you want**. Now, you need to modify `settings.local.yml` to load your new theme instead of the default one.

For this example, you'll copy the default to a new theme called *ecrire*. So under `themes/`, you should now have 2 folders: `default` and `ecrire`.

Let's configure Ecrire to use your newly created theme.

```yml
defaults:
  theme: 'ecrire'
```

You will need to restart Ecrire in order to have your new theme load.

## Structure of your theme

A basic theme has the following structure:

```
themes/ecrire
  - assets
    - fonts
    - images
    - stylesheets
      - base.css.scss
      - post.css.scss
    - javascripts
      - base.js
      - post.js
  - layouts
    - application.html.erb
  - posts
    - _post.html.erb // Post as presented on the homepage
    - index.html.erb // homepage
    - index.rss.erb // Rss Feed
    - show.html.erb // A single post
```

This is the minimum your theme must have.

#### Assets

A blank theme still need to have base.(js|css.scss) and post.(js|css.scss). The reason why it needs those is that ecrire looks for them when. Ecrire uses [Rails' Sprocket](http://guides.rubyonrails.org/asset_pipeline.html#manifest-files-and-directives) to build manage its assets. This means you can have as many (css|js) file as you want, organized the way you want. As long as you have the two required files, you are good to go.

The default theme comes with some Sprocket rules so you may want to check those if you haven't used it before.

#### layouts

`application.html.erb` is the layout ecrire uses to render your blog. You should look at the default layout to help you understand how your system need to look. One thing that is very important that you don't forget is to include the following ruby call:

```ruby
<%= yield %>
```

`yield` is a call to tell ecrire where to render the body. If you don't do it, your blog will only render your layout without any content.

#### posts/*.html.erb

This is the meat of your blog. You can create partial and build your HTML the way you like. You may want to check out the default theme's [index](https://github.com/pothibo/ecrire/blob/master/themes/default/posts/index.html.erb) to give you an idea of the possibility you have.


### Always precompile your asset in production

When you are satisfied of your theme and want it to run in production, you need to do 3 steps.

- You need to make sure your theme is set in `settings.local.yml` as shown above.
- From the terminal, enter the following command: `RAILS_ENV=production bundle exec rake assets:precompile`. If your sprocket rules were correct, the last command shouldn't return any error.
- Restart ecrire: `sudo systemctl restart ecrire`


## What you can't customize

Right now, the admin panel and its menu isn't supported within the theme. Any attempt to modify it is undefined.


Have fun theming!