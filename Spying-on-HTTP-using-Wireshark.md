https://www.wireshark.org/

### Step 1. Choose a network interface.

![Wireshark interface selection screenshot](https://raw.githubusercontent.com/jennydaman/twlinux/master/wiki_assets/wireshark/ws0.png)

### Step 2. Wireshark will begin recording.

Wait for your victim to generate network activity.

### Step 3. Stop recording

![Stop capturing packets screenshot](https://raw.githubusercontent.com/jennydaman/twlinux/master/wiki_assets/wireshark/ws1.png)

### Step 4. Filter results by "HTTP"

### Step 5. Follow the HTTP stream.

![Follow HTTP stream screenshot](https://raw.githubusercontent.com/jennydaman/twlinux/master/wiki_assets/wireshark/ws2.png)

### Step 6. Inspect HTML.

![screenshot](https://raw.githubusercontent.com/jennydaman/twlinux/master/wiki_assets/wireshark/ws3.png)

It seems that our victim was trying to access http://woottonaoit.org over an unencrypted connection. Maybe we should talk to our school administrators about [Let's Encrypt](https://letsencrypt.org/).