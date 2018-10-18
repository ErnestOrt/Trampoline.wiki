## Table of Contents
1. [Overview](#overview)
2. [I am a Newbie](#i-am-a-newbie)
   * [Register Your First Microservice](#register-your-first-microservice)
   * [Manage Your First Instance](#manage-your-first-instance)
3. [Advanced Features](#advanced-features)
   * [Microservice Groups](#microservice-groups)
   * [External Instances](#external-instances)
   * [GIT Connection](#git-connection)


## Overview

Welcome to Trampoline.

Are you Admin Spring Boot locally? Are you tired of that set of scripts? Relax, Trampoline has come into your life.

The aim is to help during the course of developing an application based on the paradigm of microservices with Spring Boot. How? Easy, thanks to a comfortable interface you can do all your brain can imagine regarding your spring boot instances... well, almost.

## I am a Newbie

Let's start registering a microservice an play with it.

### Register Your First Microservice

The first thing you should do to be able to register your first instance is visit *Settings* section.

If you are going to work with Maven as a build tool, you will have to set Maven Location on *Maven Settings* form.

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/maven_form.png)

Then, in order to register you first microservice, you will find two options:

* Register a spring-boot **from your file system**
* Register a spring-boot **from a Git repository**

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/registered_ms_forms.png)

After selecting an option, and filling the proper form, your microservice will appear on the *Microservices Registered* list.

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/registered_ms.png)

Using the right buttons, you will be able to: 

* Copy its information into the File System Registery From, to be able to reduce time on a new registration.
* Checkout and Pull another branch OR Checkout and Pull another branch and Restart instances.
* Edit its information
* Remove it.

Congratulations, you can start an instance of it! 

### Manage Your First Instance

Now that you have registered a ms, let's start one instance. To do so, let's move to *Instance* Section and select you ms inside *Launch Instance* form.

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/launch_instance_form.png)

When the ms is selected, the rest of the form will be autocompleted, you only have to click on launch button!

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/launched_instance.png)

Automatically, the new instance will appear on *Instance List*. After a while, depending on your pc performance, its status must be deployed. For each instance, you can:

* Check Git info (take a look on ms-examples provided and see gradle and maven plugins used).
* Check Logs (take a look on ms-examples provided and see spring-boot properties).
* Check Traces.
* Check Metrics.
* Restart it.
* Kill it.

Well done, now you only need to register as many ms as you may need!

## Advanced Features

Now that you had your fist contact with Trampoline, you can move to advanced features!

### Microservice Groups

Most of times, you will have to start several microservices. Doesn't seems really userfriendly to start them one by one. Here is when *Microservices Groups* come to help you. 

If you go to *Settings* section, you will find a form called *Register Microservices Group*: 

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/groups_form.png)

There you can set a name for your group and select those ms will be included on it. Once you click on *Create Group* button, you will be able to set up launching order and launch delay for each of them.

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/groups_form_detail2.png)

For instance, you can use these delays to wait for certain service/resource be ready (it could be a cache or a configuration server).

After this step, you will watch it created on *Microservice Group* list.

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/groups_list.png)

Clicking on each info icon you will remember which microservices has been included and also its delay.

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/groups_list_detail.png)

Now everything is ready to start your group, so move to *Instance* section and you select it on *Launch Group* form!

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/launch_group_form.png)

## External Instances

Sometimes, you may need to monitor other instance which is not running locally. If that's your case, you can use this features.

Go to *Settings* section and fill *Register External Instance* form.

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/external_instance_form.png)

You can check all your external instances on the following list:

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/external_instance_list.png)

Now, if you move to *Instances* section and you select it on the *External Instance* form:

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/launch_external_instance_form.png) 

You will be able to add it on *Instances List*, there, as long as will be properly set, you will be able to:

* Check Git info (take a look on ms-examples provided and see gradle and maven plugins used).
* Check Logs (take a look on ms-examples provided and see spring-boot properties).
* Check Traces.
* Check Metrics.

Notice that you will not be able to kill or restart it, unless they are running under your localhost ip (127.0.0.1).

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/launched_instance.png)

## GIT Connection

If you are not working in an opensource enviroment, you may need to set up Git creed in order to be able to make an intetraction between Tramponline and GIT.

To do so, go to *Settings* section and set up Git info on *GIT Settings* form. Notice that you can use HTTP or SSH methods:

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/git_form.png)

After that you will can go to *Microservices Registered* list:

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/registered_ms.png)

and click on Github button and Checkout and Pull another branch OR Checkout and Pull another branch and Restart instances.

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/git_detail.png)

