# multicast-lab https://github.com/caophuonghuy/multicast-lab.git

This is a simple containerlab built as a base for multicast testing. It can be modified to test more complex multicast network topologies / technologies.

The topo is simple like this:

   sender (eth1)---(1/1/c1/1) r1 (1/1/c2/1)---(eth1) receiver
   
Both sender and receiver use the same image based on ubunt 24.4 whilst r1 is Nokia SR-SIM (license needed).

After the lab boot up, can access the sender and receiver to verify the multicast.

sender:

   ffmpeg -re -stream_loop -1 -i sample.mp4 -c:v libx264 -preset ultrafast -tune zerolatency -f mpegts "udp://239.1.1.1:5000?ttl=16"
   
receiver:

   ffplay -nodisp "udp://239.1.1.1:5000?localaddr=10.0.2.200"
   
(using commands listed in /noted-command file)
