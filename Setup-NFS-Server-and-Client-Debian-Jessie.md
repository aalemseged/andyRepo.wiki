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

    mkdir -p /mnt/nfs/home/client1
    mkdir -p /var/www