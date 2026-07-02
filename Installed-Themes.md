Articulate ships with several themes, each with a slightly different feature set. Most theme behavior is exposed through simple markup methods, so adding functionality is usually straightforward. Many themes were imported from MIT licensed [Ghost](http://ghost.org) themes, and Ghost-to-Articulate migration is usually simple.

If your Disqus short name is entered into the CMS, Disqus comments are enabled on all themes. The comment provider (Disqus or Giscus) is configuration-driven — see [Comments](Comments) — and the included `CommentsDisqus.cshtml` partial dispatches to either provider automatically. Custom themes can override this partial to customize the markup.

All themes are responsive.

### Feature comparison (version 4.x and above)

| Theme         | Archive page | Tag Cloud | Search      | Author pages | Everything else |
| ------------- |:------------:|:---------:|:-----------:|:------------:|:---------------:|
| VAPOR         | &#9745;      | &#9745;   | &#9745;     | &#9745;       | &#9745;         |
| Material      | &#9745;      | &#9745;   | &#9745;     | &#9745;       | &#9745;         |
| Phantom       | &#9744;      | &#9744;   | &#9745;     | &#9745;       | &#9745;         |
| Mini          | &#9744;      | &#9744;   | &#9744;     | &#9744;       | &#9745;         |

### VAPOR

This is the default installed theme. It is a clean, simple theme originally created by [Seth Lilly](http://www.sethlilly.com/open-source/vapor/)

![VAPOR theme](https://raw.githubusercontent.com/Shazwazza/Articulate/master/assets/theme-vapor.png)

### Material

This is based on Google's [Material Design Lite](https://getmdl.io/) and their [blog template](https://getmdl.io/templates/blog/index.html).

![Material theme](https://raw.githubusercontent.com/Shazwazza/Articulate/master/assets/theme-material.png)

### Phantom

Original theme for Ghost can be found here: [https://github.com/Bartinger/phantom/](https://github.com/Bartinger/phantom/). A nice simple responsive theme.

![Phantom theme](https://raw.githubusercontent.com/Shazwazza/Articulate/master/assets/theme-phantom.png)

### Mini

The original author's site can be found here: [http://www.thyu.org/www/](http://www.thyu.org/www/) but unfortunately their demo site for the Ghost theme is down. The theme's repository is here [https://github.com/thyu/minighost](https://github.com/thyu/minighost). 

![Mini theme](https://raw.githubusercontent.com/Shazwazza/Articulate/master/assets/theme-mini.png)
