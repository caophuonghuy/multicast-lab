# multicast-lab https://github.com/caophuonghuy/multicast-lab.git

This is a simple containerlab built as a base for multicast testing. It can be modified to test more complex multicast network topologies / technologies.

The topo is simply like this:

```bash
   sender(eth1)---(1/1/c1/1)r1(1/1/c2/1)---(eth1)receiver
```

Both sender and receiver use the same image based on ubunt 24.4 whilst r1 is Nokia SR-SIM (license needed).

After the lab boot up, can access the sender and receiver to verify the multicast.

Access the multicast source (sender):
```bash
docker exec -it sender bash
```

Start sending the multicast stream

```bash
ffmpeg -re -stream_loop -1 -i sample.mp4 \
  -c:v libx264 -preset ultrafast -tune zerolatency -g 30 -keyint_min 30 -b:v 2M -maxrate 2M -bufsize 4M \
  -c:a mp2 -b:a 128k \
  -f mpegts "udp://239.1.1.1:5000?ttl=16&pkt_size=1316&buffer_size=1000000"
```

Access the multicast receiver:

```bash
docker exec -it receiver bash
```

Join the multicast group and get the multicast stream.

```bash
   ffplay -nodisp "udp://239.1.1.1:5000?localaddr=10.0.2.200"
```   
(using commands listed in /noted-command file)

Access the router in the middle:

```bash
ssh admin@r1
```

Join the multicast group and get the multicast stream.

```bash
   ffplay -nodisp "udp://239.1.1.1:5000?localaddr=10.0.2.200"
```   
(using commands listed in /noted-command file)