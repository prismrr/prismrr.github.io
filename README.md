# PRIMSRR website

PRISMRR is a research group of Development of Optimized and Safe Embedded Systems

The website is available at https://prismrr.com.br by github pages.

# Build web-site

Install packages:
```bash
sudo dnf install -y ruby-devel rubygem-jekyll
bundle install
bundle exec jekyll serve
bundle exec jekyll serve
```

# Deploy

Every push to `master` builds the site, checks the result and publishes it to the `gh-pages` branch.
Pull requests to `master` and `develop` only build and check.

The custom domain comes from the `CNAME` file in the source. Do not edit it in `gh-pages`: the next deploy overwrites that branch.
