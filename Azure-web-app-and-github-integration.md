# Welcome to the AzureWebAppGithubDemo 

In  this wiki we would learn basics of CI-CD( continuous integration -continuous Deployment). Ideally whenever there is a code change ,a new build needs to be checked in and deployed to the webserver/application server  before its  reflected on production site. In traditional system it was a multistep  process where in

* A developer first  changes the code
* Developer pakages the  code ad does unit testing
* developer checks in the code in a   repository
* sytem admin picks up  the same and puts into development platform.
* if testing passes in development then system admin promotes  the build deployment to QA
*  Once it passed qs test and performance tests the deployment happens to preprod /UAT and then prod.

> it seems like above process has lot of manual intervention.To overcome the same  CI/CD has been introduced.
in this article we try to establish basics of CI/CD using github repository and Azure webapps.
# what is covered?
 1. create a new repository in github
 1. clone it into local git repository
   1.  create a basic version of index.html
1.  checkin  the firt version of html to github
1.  configure azure website to  pull the  index.html  version 1 from github and show in the production site
1.  edit and checking  the second version of index.html to github
1.  observe the CI-CD on azurw production website
1.  checkin a wrong version of code and revert back the build in azure production website

##  1. create a new repository in github
*  Login to your github acount and click  a new repository to crate a new repo. Its assumed that you allready have a github acount. if not create it .
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/github-newrepo.png)
* create  the  repository with details 
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/github-reponame.png)
* click on click
 on setup in desktop.
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/github-setupdesktop.png)
### clone it into local git repository
* click on clone
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/clone-repository.png)
* open clone repository
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/githu-openclonerepository.png)
* create a html document index.html with the content "this is first web page version_one"
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/github-creatingindex.html.png)
* check in to github 
*  add summary 
* click commit to master
* click on push t origin
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/github-checkin.png)


###   configure azure website to  pull the  index.html 
* Loginto azure
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azur-signin.png)
* create resource
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-window.png)
* click on webapps
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-createwebappresource.png)
* create webapps
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-createresourcepage.png)
* chech all resources and click on the created app service
  ![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-allresource.png)

click on overview

![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-overviewurlclick.png)
click on the website url and view the default page
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-appservicedetails.png)
 ![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-defaulturlpage.png)

* configure required settings
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-configuredrequiredsettings.png)
* set the github account
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-accountsetting.png)
* login to github
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-githublogin.png)
* configure project for  Deployment 
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-selectproject.png)
* click on Ok  it will show below screen. click on sync
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-deploymentoptionclickagain.png)
* 
 launch created site AzureWebAppGithubDemo.azurewebsites.net. it should show the the  first version of the site page

![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-website-version1.png)
* change index.html  with content as second version   checkin to github and refresh the website page
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-website2-second_version.png)

### How to  redeploy previous version
*  in case a version deployed is wrong we can allways redeploy back  the old version on  the site
lets assume  there was a 4th version deployed  on site  , latter it was decided  to fall back to 3rd version . how to do that 
1.  click on  deployment option 
1.  select the version and use redeploy ,
1.  Verify  the website.
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-redeployment-step1.png)
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-redeployment-step12png)
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-redeployment-step3.png)
![](https://github.com/mahuadasgupta/AzureWebAppGithubDemo/blob/master/Images/azure-redeployment-step4.png)
