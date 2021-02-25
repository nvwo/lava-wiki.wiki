# NAME  
<pre>
lava-daemon - run the LAVA scheduler as a daemon
</pre>
# SUMMARY 
<pre> 
lava-daemon provides daemonisation support for the scheduler within lava-server for compatibility with sysvinit and can be used with other init systems which do not support scripts without internal daemonisation support.
</pre>
# USAGE  
<pre>
lava-daemon passes all arguments down to the wrapped process, in the case of LAVA, this is lava-server.
</pre>
# LIMITATIONS  
<pre>
lava-daemon was written for lava-server and has some hardcoded values:
PIDFILE = '/var/run/lava-server.pid'
LOGFILE = '/var/log/lava-server/lava-scheduler.log'
DAEMON = '/usr/bin/lava-server'
</pre>

# AUTHOR  
<pre>
Linaro Validation Team
</pre>
# COPYRIGHT  
<pre>
2010-2017, Linaro Limited
October 4, 2017	2017.10
</pre>

<pre>
Source file:	lava-daemon.1.en.gz (from lava-server )
Source last updated:	2017-10-04T07:54:36Z
Converted to HTML:	2020-08-08T10:41:18Z
</pre>
