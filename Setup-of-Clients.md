## Install Puppet Agent

The Puppet agent software must be installed on any server that the Puppet master will manage. In most cases, this will include every server in your infrastructure.

Perform these steps on all of your agent servers.

Enable the official Puppet Labs collection repository with these commands:

    cd ~ && wget https://apt.puppetlabs.com/puppetlabs-release-pc1-trusty.deb
    sudo dpkg -i puppetlabs-release-pc1-trusty.deb

Then install the puppet-agent package:

    sudo apt-get update
    sudo apt-get install puppet-agent

Now that the Puppet agent is installed, start it with this command:



    sudo apt-get update
    sudo apt-get install puppet-agent

sudo /opt/puppetlabs/bin/puppet resource service puppet ensure=running enable=true

The first time you run the Puppet agent, it generates an SSL certificate and sends a signing request to the Puppet master. After the Puppet master signs the agent's certificate, it will be able to communicate with and control the agent node.

Remember to repeat this section for all of your Puppet agent nodes.