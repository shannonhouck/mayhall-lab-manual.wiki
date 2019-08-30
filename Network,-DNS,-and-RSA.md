# Set Up Static IP/DNS

A static IP allows you to log into your workstation securely from off-campus. Your workstation must be hooked up to an active ethernet port for this to work.

A DNS allows you to “name” your workstation on the network, so you can use `ssh shouck@spektor.chem.vt.edu` instead of having to remember and type out the whole static IP address. It’s much more convenient! (Note that your DNS name will always have a `.chem.vt.edu` attached to the end of it.)

To set these up, do the following:

To set these up, do the following:

1. Go to **Settings > Network**.

2. In **Network**, you should see a **Wired** subsection. Click on the settings icon.

3. Go to **Wired > IPv4**. Change method to “Manual” and fill out the fields in the **Addresses** and **DNS** subsections appropriately.

4. Click “Apply” and you should be good to go!

# Access The Workstation Remotely

If you have VPN or open port set up, or if you are on the eduroam network, you can access your workstation remotely by using a secure shell client, `ssh`.

```
$ ssh [username]@[workstation].chem.vt.edu
```

You may be prompted for a password. For Linux and MacOS systems, you shouldn’t have to do any additional installations for this program. For Windows systems, you may have to use PuTTY (MobaXTerm may also come with `ssh` pre-packaged, but I’m not sure).

# VPN and Setting Up Ports

In order to access your computer remotely, If you have a Mac or Windows machine, there’s a nice VPN client provided by Virginia Tech. Instructions can be found on the Virginia Tech website:

https://www.nis.vt.edu/ServicePortfolio/Network/RemoteAccess-VPN.html

However, if you have a Linux machine, don’t want to deal with the hassle of a VPN, and/or want to stick it to the man, you may want to consider opening a port on your workstation. Someday, our IT department may consider this a security risk. Today is not that day.

[ Under construction!! ]

# Setting Up RSA Keys

[ Under construction!! ]
