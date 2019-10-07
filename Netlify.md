# Netlify

Out of the box, Netlify has nothing to do with this repo. I know, it's a little misleading. That said, if you intend to continuously deploy your project, Netlify is the easiest tool I've found. To link Prismic to Netlify, simply setup a Build Hook, copy and paste that URL into Prismic's webhooks found under settings. Now every time you push to your repo's `master`, Netlify will rebuild and redeploy your site. 
