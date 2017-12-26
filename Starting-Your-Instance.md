1. Make a Google Cloud account (https://console.cloud.google.com/).

2. Once created and logged in, you have to create a project.

<img src="https://github.com/verydanny/iotaGoogleCloudInstance/raw/master/static/images/gc1.png" style="max-width: 450px">  

3. Once the box opens, create a new project "+", call it "Iota".

4. In the search box, type in `Instance`, and click on the result that says `Instances, Compute Engine`.

5. It'll take some time to start this service, but once it's started, click "Create".

6. Call the instance something like, "iota-full-node-1"

7. Pick a zone, if you're in the US, pick east, central, or west. The closer it is to you, the faster you can
ssh, etc. Here's the location of all specific zones: (https://cloud.google.com/compute/docs/regions-zones/)

8. Pick at least 2vCPU and 4gb or ram, recommended is 6gb+ and 4 cores, but that can get pricey.
***Update 12/26/2017:*** After extensive testing, all you really need is 2core/6gb/128gb (SSD Recommended).

9. Change your boot disk to Ubuntu 17.10, it's the latest and won't require a reboot. Make sure you give yourself at least
96gb of HD space (I recommend). Pick SSD for faster read/write or standard for cheaper but slower read/write.

10. **Important:** Under Identity and API access, make sure "Allow full access to all Cloud APIs" is checked.

11. **Important:** Under Firewall, make sure "Allow HTTP traffic" and "Allow HTTPS traffic" is checked.

12. Create instance, once it's done we have to enable all the ports.

13. We must enable all the ports for IRI and nelson to work properly, In the search box type `External IP addresses`. You'll see your server, make sure you change the IP from `Ephemeral` to `Static`.

<img src="https://github.com/verydanny/iotaGoogleCloudInstance/raw/master/static/images/gc2.png" style="max-width: 450px">  

14. Now we have to enable the necessary ports. Click `Firewall rules` on the left side. Create a new firewall rule,
we have 4 ports we have to open (14265, udp 14600, tcp 15600, and 16600 for nelson).

15. Start with 14265, call it something like iota-14265-in,   
Direction of traffic: `Ingress`  
Action on match: `Allow`,  
Targets:  `All instances in the network`  
IP ranges: `0.0.0.0/0`  
Specified protocols and ports: `tcp; udp:14265;`

16. Repeat this except call the new one iota-14265-out, and Direction of traffic: `Egress`.

17. Repeat the same for port 16600.

18. For udp 14600, you only have to do Specified protocols and ports: `udp:14600;`, for tcp `tcp:15600`.

19. Remember to do both in and out ( `Ingress` and `Egress` ).

20. Go back to Instances, Google Compute, click on `SSH` to access the shell and part 2, Installing IRI.

<img src="https://github.com/verydanny/iotaGoogleCloudInstance/raw/master/static/images/gc3.png" style="max-width: 450px">  