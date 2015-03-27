### How to install node.js on Ubuntu 14.06

> sudo apt-get update  

### Next, we will install some needed packages, like so:

sudo apt-get install python-software-properties software-properties-common python g++ make  

### Okay, now we'll add a Node.js PPA repository, which we will use to install Node.js shortly:

sudo add-apt-repository ppa:chris-lea/node.js  

### Now let's update the package lists, since we just added the repository:

  
sudo apt-get update  

### We'll now finally install Node.js:

  
sudo apt-get install nodejs  

### Before we congratulate ourselves for installing Node.js, we will check to make sure it's installed. 
**Execute the following command:**

node -v  

### If Node.js is installed, you will see something like this:

node -v
v0.10.26  

### **You can now congratulate yourself.**