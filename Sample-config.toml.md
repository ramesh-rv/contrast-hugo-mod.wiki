Copy the below sample and edit the configuration for your blog

```
baseURL = "/"
languageCode = 'en-us'
title = "Enter Blog Title Here"
theme = "contrast-hugo-mod"

relativeURLs = true



[params]
   minimal = true
   excerpts = false
   description = "Some description about your blog"
   


[[menu.main]]
    identifier = "about"
    name = "About"
    url = "/about/"
    weight = 20

[[menu.main]]
    identifier = "home"
    name = "Home"
    url = "/"
    weight = 20
     
    
[[menu.main]]
    identifier = "tag"
    name = "Tags"
    url = "/tags/"
    weight = 20
       
 [[menu.main]]
    name = "GitHub"
    url = "https://github.com/<your-github-username>"
    
[[menu.main]]
    name = "LinkedIn"
    url = "https://www.linkedin.com/in/<your-linkedin-username>"

```