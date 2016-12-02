# From GIT to OS - Continues Integration with the Open Build Service

Getting a new Linux appliance with every commit you push sounds awesome but impossible, right? Not with the Open Build Service, the Free Software build and distribution system which powers openSUSE, ownCloud or Tizen! Usually a lot of manual work is necessary to create your custom Linux appliance, but the Open Build Service abstracts all the complicated technologies and makes this task as easy as pie. In this talk we will show you how we plug several open source technologies together to create Linux appliances in a fully automated, continued integration cycle. 

Starting with a commit to your favorite version control system GIT, the OBS will automatically build, with the power of KIWI, an ready to use image of an operating system. And to finish the continues integration cycle openQA will run automated tests to make sure your appliance still works as expected.

If you still manually build and test your Linux appliances, this talk is for you!