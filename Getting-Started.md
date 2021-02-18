Below you will find all the step by step information for using the template in your project

_Do note that these step take time to finish it depends on you internet connection_

# Composer Way
`composer create-project deadmantfa/yii2-advanced-template-starter`

# Github Way

## 1. Use the template
You can use the traditional way of cloning or downloading the project, or you could use the GitHub use template feature.

* Goto [yii2-advanced-template-starter](https://github.com/deadmantfa/yii2-advanced-template-starter)
* Click on Use Template (Check the image below)

[![use-template.png](https://i.postimg.cc/2SBvRVLL/use-template.png)](https://postimg.cc/4Ysnp45X)

_This will create a new repo for you and get all template there without any of the history_

## 2. Clone your new template generated repo
* Using your own method now you can clone the newly created repo to your local machine

# Setting up the project
## 1. Initial Setup for local development

Here you will set up local development enviroment

### 1a. Install [Virtualbox](https://www.virtualbox.org/wiki/Downloads)
### 1b. Install [Vagrant](https://www.vagrantup.com/downloads.html)
### 1c. Create GitHub personal API Token
* Generate token (https://github.com/settings/tokens) - [Read More](https://github.com/blog/1509-personal-api-tokens) 
### 1d. Configure the project
* Goto the project folder
* Goto `vagrant/config` folder
* Run `cp vagrant-local.example.yml vagrant-local.yml`
* Open the file
* Replace the place holders with your information (Descriptions for each mentioned)

	* `<your-personal-github-token>` - Replace with the token you created in the previous step
	* `<your-wildcard-domain-name-without-asterisk>` - Domain which will be used eg. pg.test, whatsup.test, wd.test _(I recommend using .test domain as it wont conflit with your dns and will be used only locally)_
	* `<your-main-database-name>` - Database name for development (use underscore and not hypens)
	* `<your-test-database-name>` - Database name which will be used for automated testing (use underscore and not hypens)
	* `<your-admin-email-id>` - Admin email
	* `<your-admin-username>` - Admin username
	* `<your-admin-password>` - Admin Password _(Do not use special chars and should be 6 chars long)_
	* `<your-admin-role>` - Admin Role name eg. god, superadmin, etc

### 1e. Goto the root folder of the project
### 1f. Run command
* `vagrant up`

For more information on Yii2 Vagrant Setup (For windows users) - Go [Here](https://www.yiiframework.com/extension/yiisoft/yii2-app-advanced/doc/guide/2.0/en/start-installation)

## 2. Follow the on-screen instructions
Eg.
[![after-install.png](https://i.postimg.cc/NGD3nDwz/after-install.png)](https://postimg.cc/WtDYFMzG)
