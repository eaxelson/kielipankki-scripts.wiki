# Old HFST Server

## The server

The HFST server is located in ****.
The IP address is ****.

We offer no backup for users' files or other data. 
If you work on HFST code, commit your changes regularly to our Github repo or keep your own copies.

## Troubleshooting

If the server does not accept connections, log in locally to the computer and try the following:

(1) Run

<nowiki>
    
    ifconfig -a
    
</nowiki>

to see if the IP address has changed due to changes in the department network.

(2) If this doesn't solve the problem, run

<nowiki>
    
    ps -ef | grep sshd
    
</nowiki>

to see if sshd is running. You should see something like

<nowiki>
    
    UID    .....    CMD
    root   ......   /usr/sbin/sshd -D
    
</nowiki>

in the output. Another way to examine sshd is

<nowiki>
    
    sudo service ssh status
    
</nowiki>

You can start sshd with:

<nowiki>
    
    sudo service ssh start
    
</nowiki>

(3) To check if the machine listens to port 22:

<nowiki>
    
    sudo netstat -nlp | grep :22
    
</nowiki>

You should see something like

<nowiki>
    
    tcp    ......  0.0.0.0:22 .... LISTEN  PROCESS_NUMBER|sshd
    
</nowiki>

in the output. To see if the firewall allows connections to port 22:

<nowiki>
    
    sudo ufw status
    
</nowiki>

If not, allow connections:

<nowiki>
    
    sudo ufw allow 22
    
</nowiki>


(4) It is possible that ssh just needs to be restarted (or stopped and started again) e.g. due to electricity breaks: 

<nowiki>
    
    sudo service ssh [restart|stop|start]
    
</nowiki>
