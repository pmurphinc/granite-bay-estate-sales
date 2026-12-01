# Granite Bay Estate Sales

A six-page static website for granitebayestatesales.com. It uses plain HTML and CSS, with no build step or runtime dependencies.

## Preview locally

From this folder, run `python3 -m http.server 8080` and open http://localhost:8080.

## Deploy to Hostinger

1. Confirm that the Hostinger account has a web or cloud hosting plan and select a custom HTML site in hPanel. The domain registration alone does not provide hosting.
2. Go to **Websites → Import site → Deploy from GitHub**. For an existing custom HTML site, use **Manage site → Advanced → Git**.
3. Connect a GitHub account that can authorize Hostinger for this repository. Select **pmurphinc/granite-bay-estate-sales**, branch **main**, and the website's document root. Hostinger normally defaults to **public_html**.
4. Deploy and open the HTTPS website. Check the homepage, navigation, Upcoming Sales link, and tap-to-call link on a phone. If launching on granitebayestatesales.com, verify the www hostname as well. Preserve existing mail DNS records when connecting or changing web DNS.

[Hostinger's Git deployment guide](https://www.hostinger.com/support/1583302-how-to-deploy-a-git-repository-in-hostinger/)

## Update the site

The homepage is `index.html`. Each other page has its own `index.html` under its URL folder. Shared styles and images are under `assets/`. The site directs shoppers to the company's EstateSales.org profile for posted sales. Review the public phone number and listing link before publishing. The contact page uses tap-to-call, so there is no form backend to configure.

The original logo was recovered from the previous website. The homepage photo is illustrative.
