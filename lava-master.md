# NAME 
<pre>
lava-master - run the LAVA master dispatcher as a daemon
</pre>
# SUMMARY 
<pre> 
lava-master provides daemonisation support for the zeromq master dispatcher within lava-server for compatibility with sysvinit and can be used with other init systems which do not support scripts without internal daemonisation support.
</pre>
# USAGE 
<pre> 
lava-master passes all arguments down to the wrapped process, in the case of LAVA, this is lava-server manage dispatcher-master.
</pre>
# OPTIONS  
<pre>
Options can be passed by editing /etc/lava-server/lava-master
</pre>
# LIMITATIONS 
<pre> 
lava-master was written for lava-server and has some hardcoded values:
PIDFILE = '/var/run/lava-master.pid'
LOGFILE = '/var/log/lava-server/lava-master.log'
</pre>

# SYSTEMD SUPPORT  
<pre>
The default install uses systemd translation of the sysvinit script but a systemd service file is available, if desired:
/usr/share/lava-server/lava-master.service

This file can be copied to /lib/systemd/system/.
</pre>

# AUTHOR  
<pre>
Linaro Validation Team
</pre>
# COPYRIGHT  
</pre>
2010-2017, Linaro Limited
October 4, 2017	2017.10
<pre>

<pre>
Source file:	lava-master.1.en.gz (from lava-server )
Source last updated:	2017-10-04T07:54:36Z
Converted to HTML:	2020-08-08T10:41:21Z
</pre>