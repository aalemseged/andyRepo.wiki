## Install NTP

Because it acts as a certificate authority for agent nodes, the Puppet master server must maintain accurate system time to avoid potential problems when it issues agent certificates--certificates can appear to be expired if there are time discrepancies. We will use Network Time Protocol (NTP) for this purpose.

First, take a look at the available timezones with this command:

    timedatectl list-timezones

This will give you a list of the timezones available for your server. When you find the region/timezone setting that is correct for your server, set it with this command (substitute your preferred region and timezone):

    sudo timedatectl set-timezone America/New_York

Install NTP via apt-get with these commands:

    sudo apt-get update
    sudo apt-get -y install ntp

Open ntp.conf for editing:

    sudo vi /etc/ntp.conf

Add the time servers from the NTP Pool Project page to the top of the file (replace these with the servers of your choice):
/etc/ntp.conf excerpt

server 0.us.pool.ntp.org
server 1.us.pool.ntp.org
server 2.us.pool.ntp.org
server 3.us.pool.ntp.org

Save and exit.

Start NTP to add the new time servers:

    sudo service ntp restart

Now that our server is keeping accurate time, let's install the Puppet Server software.

## Install Puppet Server

Puppet Server is the software that runs on the Puppet master server. It is the component that will push configurations to your other servers, which will be running the Puppet agent software.

Enable the official Puppet Labs collection repository with these commands:

    cd ~ && wget https://apt.puppetlabs.com/puppetlabs-release-pc1-trusty.deb
    sudo dpkg -i puppetlabs-release-pc1-trusty.deb
    sudo apt-get update

Install the puppetserver package:

    sudo apt-get -y install puppetserver

Puppet Server is now installed on your master server, but it is not running yet.

## Configure Memory Allocation

By default, Puppet Server is configured to use 2 GB of RAM. You should customize this setting based on how much free memory your master server has, and how many agent nodes it will manage.

First, open /etc/default/puppetserver in your favorite text editor. We'll use vi:

    sudo vi /etc/default/puppetserver

Then find the JAVA_ARGS line, and use the -Xms and -Xmx parameters to set the memory allocation. For example, if you want to use 3 GB of memory, the line should look like this:
Memory Allocation

JAVA_ARGS="-Xms3g -Xmx3g"

Save and exit when you're done.
Start Puppet Server

Now we're ready to start Puppet Server with this command:

    sudo service puppetserver restart

Next, enable Puppet Server so that it starts when your master server boots:

sudo /opt/puppetlabs/bin/puppet resource service puppetserver ensure=running enable=true

Puppet Server is running, but it isn't managing any agent nodes yet. Let's learn how to install and add Puppet agents!