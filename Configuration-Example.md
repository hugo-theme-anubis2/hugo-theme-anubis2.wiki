# Minimum Configuration

This is the minimum configuration for anubis2.

```toml
baseURL = "https://hugo-theme-anubis2.netlify.app/"
languageCode = "en-us"
theme = "anubis2"
title = "Anubis2 Demo Site"

[params]
author = "Junyi"
```

Based on this minimal configuration, you can add some configurations to enable Anubis2's features.

# Full Configurations

```toml
baseURL = "https://hugo-theme-anubis2.netlify.app/"
languageCode = "en-us"
theme = "anubis2"
title = "Anubis2 Demo Site"

[params]
author = "Junyi"
# description = "Anubis2 is another simple minimalist theme for Hugo blog engine."
# dateFormat = "2006-01-02"
paginationSinglePost = true # true, false (default: false)
colorTheme = "auto"         # "auto", "light", "dark" (default: "auto")
colorThemeSwitcher = true   # true, false (default: false)

readMore = false            # show "read more" link (default: false)
readNextPosts = 2           # 
copyCodeButton = true       # enable 'copy' code button (default: false)
rssAsSocialIcon = true      # show RSS button
# locale = "en-us"
mathjax = false             # enable `mathjax` to show math equations, disable it to speedup your website loading. (default: false)
toc = true                  # enable "Table of Contents" (default: false)

# GiscusRepo = "Junyi-99/hugo-theme-anubis2"
# GiscusRepoId = "R_kgDOLEp76Q"
# GiscusCategory = "General"
# GiscusCategoryId = "DIC_kwDOLEp76c4CcbPS"
# GiscusLazyLoad = false
# GiscusDataMapping = "pathname"

# [[params.social]]
# id = "docs"
# url = "https://gohugo.io/documentation/"

# [[params.social]]
# id = "github"
# url = "https://github.com/Junyi-99/hugo-theme-anubis2"

# [params.UmamiAnalytics]
# enabled = true
# dnt = false
# id = "e4f661ff-9a8c-49d4-b3cc-2efe553e3973"                                            # Website ID
# datacache = false
# url = "https://eu.umami.is/script.js"
# shareUrl = "https://eu.umami.is/share/RIETUMwZn4IBMIr8/hugo-theme-anubis2.netlify.app"
```

