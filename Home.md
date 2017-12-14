Based on [this video](https://www.youtube.com/watch?v=3wkR8GyDODs)  
* Get [GIT for Windows](https://git-scm.com/downloads) installed  
* Get [HUGO](https://gohugo.io/) installed  
* Get a PUBLIC [GitHub](https://github.com) ACCOUNT  
* Create a HUGO directory where you need it  
```$ ~/Documents/HUGO/```  
* Create a HUGO SITE directory in it, to host this example web site  
```$ ~/Documents/HUGO/example-hugo-site```  
* Open GitBash in the HUGO SITE directory  
* If required add the [proxy](https://forum.freecodecamp.org/t/git-behind-a-proxy-server/13187) for your company in your config  
```$ git config --global http.proxy http://myproxy.acme.com:80```  
* GIT Initialize the HUGO SITE directory  
```$git init```
* Clone the CACTUS HUGO TEMPLATE  
```$git submodule add https://github.com/digitalcraftsman/hugo-cactus-theme.git themes/cactus```  
* Copy over the example web site to get all file initialised  
```$cp themes/cactus/exampleSite/* . -r```  
* Edit the "new" config.toml with our web site value    
	Change themesDir = "themes"  
	Change
        title = "My Manu example web site"  
	theme = "cactus"  
	Change name = "Emmanuel"  
	_And whatever else you feel like changing_  
* Go to the content/post folder  
```$ cd content/post/```
* Remove all the post but the first-post.md  
```$rm creating-a-new-theme.md hugoisforlovers.md migrate-from-jekyll.md goisforlovers.md```
* Change the first post to final  
`$ notepad content/post/first-post.md`  
	Change draft from "true" to "false"  
	_ALTERNATIVELY_  
`$ hugo undraft content/post/first-post.md`  
* From GitHub, create a new repo for that project "example-hugo-site"  
* Initialize your remote GIT repo path  
```$ git remote add origin https://github.com/EmmanuelGit/example-hugo-site.git```  
* Initialise your remote GOIT content for that repo  
`$ git status`  
	`$ git add -all`  
	`$ git commit -m "First Commit"`  
	`$ git push -u origin master`  
	Enter the username and password of your PUBLIC GITHUB account  
* In GitHub, you should now see all these new files  

* Create the website with HUGO, in the DOCS (local) folder  
* We need it in the docs folder to publish through GITHUB  

* Edit config.toml  
	Add 'publishDir = "docs"' to the file  
	Edit baseurl so it contains the URL of your example web site `baseurl = "https://emmanuelgit.github.io/example-hugo-site/"`  
* Generate the web site  
	`$hugo`
* You will find a new folder "docs" which contains the web site
*  Now let's publish the folder to GITHUB
`	$git status`  
	`$git add --all`  
	`$git commit -m "Initial web site"`  
	`$git push`  
* Go to GITHUB settings, in the GITHUB pages section, select master branch / docs folder and save  

* It takes some time before the web page is visible/uploaded in GitHub  

