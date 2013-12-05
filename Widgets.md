You can easily embed liftie widget on your page. All you need is resort name
Go to liftie, find your resort, click on its name.
The URL in the window should look like this:
    http://liftie.info/resort/{name}

In HTML add this:

```html
   <!-- in the place where you want your widget rendered -->  
   <div class="liftie-widget" data-resort="sugarloaf">

   <!-- at the bottom of page body -->
   <script src="http://liftie.info/scripts/liftie-embed.min.js" defer />
```

You probably need some basic styling:

```css
.liftie-widget iframe {
  width: 250px;
  margin: 0 auto;
  padding: 10px;
  background-color: #f2f2f2;
  border: 0;
  overflow: none;
}
```
<pre>
<style>
.liftie-widget iframe {
  width: 250px;
  margin: 0 auto;
  padding: 10px;
  background-color: #f2f2f2;
  border: 0;
  overflow: none;
}
</style>
</pre>

And here's you widget:
{{{
<div class="liftie-widget" data-resort="sugarloaf">
<script src="http://liftie.info/scripts/liftie-embed.min.js" defer />
}}}


