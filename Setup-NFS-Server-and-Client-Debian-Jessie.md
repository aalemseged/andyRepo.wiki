## Introduction

NFS stands for Network File System; through NFS, a client can access (read, write) a remote share on an NFS server as if it was on the local hard disk. This documentation shows two different NFS exports:

* the export of a client directory that stores files as user nobody / nogroup without preserving filesystem permissions and 
* export of the /var/www directory which preserves permissions and ownerships of files, as required on a hosting server setup.

### 1. Preliminary Note

Two Debian Jessie systems are used:

* NFS Server: pmaster.home, IP address: 192.168.33.20
* NFS Client: pclient.home, IP address: 192.168.33.30

### 2. Installing NFS

**Server:**

Install NFS server packages on the server

    apt-get install nfs-kernel-server nfs-common

**Client:**

On the client we can install NFS as follows (this is actually the same as on the server):

    apt-get install nfs-common

### 3. Exporting Directories on the Server

**Server:**

Create the /home/pclient directory

    mkdir /home/pclient
    chown nobody:nogroup /home/pclient
    chmod 755 /home/pclient

The /var/www directory exists most likely on your server. If not, then create it:

    mkdir /var/www
    chown root:root /var/www
    chmod 755 /var/www

Now we must modify /etc/exports where we "export" our NFS shares. We specify /home/pclient and /var/www as NFS shares and tell NFS to make accesses to /home/pclient as user nobody (to learn more about /etc/exports, its format and available options, take a look at

> vim /etc/exports

    /home/pclient           192.168.0.101(rw,sync,no_subtree_check)
    /var/www                192.168.0.101(rw,sync,fsid=0,crossmnt,no_subtree_check,no_root_squash)

(The no_root_squash option makes that /var/www will be accessed as root.)

To apply the changes in /etc/exports, we restart the kernel nfs server

    /etc/init.d/nfs-kernel-server restart

### 4. Mounting the NFS shares on the Client

**Client:**

First we create the directories where we want to mount the NFS shares, e.g.:

    mkdir -p /mnt/nfs/home/pclient
    mkdir -p /var/www

If the direcory /var/www exists already on your server, then stop apache, rename the directory and create a new empty directory as mountpoint

    /etc/init.d/apache2 stop
    mv /var/www /var/www_bak
    mkdir -p /var/www 

Afterwards, we can mount them as follows:

    mount 192.168.33.20:/home/pclient /mnt/nfs/home/pclient
    mount 192.168.33.20:/var/www /var/www

You should now see the two NFS shares in the outputs of

> df -h

    [root@client ~]# df -h
    Filesystem            Size  Used Avail Use% Mounted on
    /dev/mapper/vg_server2-LogVol00           9.7G  1.7G  7.5G  18% /
    tmpfs                 499M     0  499M   0% /dev/shm
    /dev/sda1             504M   39M  440M   9% /boot
    192.168.33.20:/home/pclient   9.7G  1.7G  7.5G  19% /mnt/nfs/home/pclient
    192.168.33.20:/var/www        9.7G  1.7G  7.5G  19% /var/www
    [root@client ~]#

and

> mount

    [root@client ~]# mount
    /dev/mapper/vg_server2-LogVol00 on / type ext4 (rw)
    proc on /proc type proc (rw)
    sysfs on /sys type sysfs (rw)
    devpts on /dev/pts type devpts (rw,gid=5,mode=620)
    tmpfs on /dev/shm type tmpfs (rw)
    /dev/sda1 on /boot type ext4 (rw)
    none on /proc/sys/fs/binfmt_misc type binfmt_misc (rw)
    sunrpc on /var/lib/nfs/rpc_pipefs type rpc_pipefs (rw)
    192.168.33.20:/home/client1 on /mnt/nfs/home/client1 type nfs (rw,vers=4,addr=192.168.33.20,clientaddr=192.168.33.30)
    192.168.33.20:/var/www on /var/www type nfs (rw,vers=4,addr=192.168.0.100,clientaddr=192.168.33.30)
    [root@client ~]#

### 5. Testing

On the client, you can now try to create test files on the NFS shares:

**Client:**

    touch /mnt/nfs/home/pclient/test.txt
    touch /var/www/test.txt

Now go to the server and check if you can see both test files:

**Server:**

> ls -l /home/pclient/

    [root@server ~]# ls -l /home/client1
    total 0
    -rw-r--r-- 1 nobody nogroup 0 Feb 02 16:58 test.txt
    [root@server ~]#

> ls -l /var/nfs

    [root@server ~]# ls -l /var/www
    total 0
    -rw-r--r-- 1 root root 0 Feb 02 16:58 test.txt
    [root@server ~]#

### 6. Mounting NFS Shares At Boot Time

Instead of mounting the NFS shares manually on the client, you could modify /etc/fstab so that the NFS shares get mounted automatically when the client boots.

**Client:**

Open /etc/fstab and append the following lines:

> vim /etc/fstab

    [...]
    192.168.33.20:/home/pclient  /mnt/nfs/home/pclient   nfs      rw,sync,hard,intr  0     0
    192.168.33.20:/var/www  /var/www   nfs      rw,sync,hard,intr  0     0

Instead of rw,sync,hard,intr you can use different mount options. To learn more about available options, take a look at

    man nfs

To test if your modified /etc/fstab is working, unmount the shares and run mount -a:

    umount /mnt/nfs/home/pclient
    umount /var/www
    mount -a 

You should now see the two NFS shares in the outputs of

> df -h

    [root@client ~]# df -h
    Filesystem            Size  Used Avail Use% Mounted on
    /dev/mapper/vg_server2-LogVol00      9.7G  1.7G  7.5G  18% /
    tmpfs                 499M     0  499M   0% /dev/shm
    /dev/sda1             504M   39M  440M   9% /boot
    192.168.33.20:/home/pclient   9.7G  1.7G  7.5G  19% /mnt/nfs/home/pclient
    192.168.33.20:/var/www        9.7G  1.7G  7.5G  19% /var/www
    [root@client ~]#

and

> mount

    [root@client ~]# mount
    /dev/mapper/vg_server2-LogVol00 on / type ext4 (rw)
    proc on /proc type proc (rw)
    sysfs on /sys type sysfs (rw)
    devpts on /dev/pts type devpts (rw,gid=5,mode=620)
    tmpfs on /dev/shm type tmpfs (rw)
    /dev/sda1 on /boot type ext4 (rw)
    none on /proc/sys/fs/binfmt_misc type binfmt_misc (rw)
    sunrpc on /var/lib/nfs/rpc_pipefs type rpc_pipefs (rw)
    192.168.33.20:/home/pclient on /mnt/nfs/home/pclient type nfs (rw,vers=4,addr=192.168.0.100,clientaddr=192.168.33.30)
    192.168.33.20:/var/www on /var/www type nfs (rw,vers=4,addr=192.168.33.20,clientaddr=192.168.33.30)
    [root@client ~]#

### 7. References


    Linux NFS: [http://nfs.sourceforge.net/](http://nfs.sourceforge.net/)
    Debian: [http://www.debian.org/](http://www.debian.org/)