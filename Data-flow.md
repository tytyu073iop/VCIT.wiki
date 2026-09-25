```
GET /:prompt
  -> main.startRenderSite(prompt)
       -> siteLifeCycle.beginSiteCreation()   // new Site, returns id
       -> aiChat.renderSite(prompt)           // async OpenRouter call
            .then -> siteLifeCycle.setSiteContent(id, html)
  -> responds with pollingPage(id)

GET /isready/:id -> siteLifeCycle.isSiteReady(id)
GET /site/:id    -> siteLifeCycle.getSite(id).getContent()
```