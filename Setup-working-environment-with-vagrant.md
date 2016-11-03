* Create a directory called vagrant in your home directory
* Inside vagrant directory we create another directory e.g hpc, this helps us if we have many projects with vagrant we can manage it in different directories.
* Install vagrant (apt-get install vagrant)
* Add base box from the internet (vagrant box add {title} {url}
* Initialize the box with the command vagrant init {title} Note: title is optional, we use it if we have many base boxes. After this a Vagrantfile will be created on that directory.
* Edit the Vagrantfile with your favorite editor (vim Vagrantfile)
   * Change config.vm.box value from "base" to the title that you used to add the box "{title}"
   * Enter list of configurations to create two more machines
     e.g. config.vm.define :pmaster do |pmaster|
            pmaster.vm.hostname = "pmaster"
            pmaster.vm.network :private_network, ip: "192.168.33.20"
          end
          config.vm.define :pclient do |pclient|
            pclient.vm.hostname = "pclient"
            pclient.vm.network :private_network, ip: "192.168.33.30"
          end
    * The above configurations will create two virtual machines with their hostname and ipaddress, we can add more if we want. 
* Start the machine with the command vagrant up, this will bring all the machines created in that directory plus on that particular Vagrantfile.
   * If needed we can start only a specific machine by using vagrant up {hostname}
* Finally we can ssh to the machines with the command vagrant ssh {hostname} Note: we use the hostname parameter if we have more than one machine. 
