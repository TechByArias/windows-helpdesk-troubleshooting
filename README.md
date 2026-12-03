# Windows Help Desk Troubleshooting

Welcome! If you're learning IT support or trying to understand how to troubleshoot a Windows computer, you're in the right place.

I'm building this project to share what I'm learning as I develop my IT support and cybersecurity skills. I want to explain not just which commands to use, but what they do, why they matter, and how you can apply them in real-world situations.

Let's learn together!

## The Scenario: A Medical Clinic 

Imagine you're working in IT support at a medical clinic. An employee contacts you because they can't access an application they need for work.

Instead of guessing, let's investigate the problem and gather evidence. I'll walk you through basic Windows troubleshooting and explain each step along the way.

## Step 1: Let's Use `ipconfig`

Before troubleshooting a network problem, let's find out how the computer is configured.

On your Windows computer:

1. Press **Windows key + R**.
2. Type `cmd` and press Enter.
3. Type `ipconfig` and press Enter.

The `ipconfig` command displays information about your computer's network configuration. Think of it as asking your computer, "What network settings are you currently using?"


Let's break down what you'll see.

![Windows ipconfig output with personal network details concealed](ipconfig2.png)

### Connection-Specific DNS Suffix
DNS stands for Domain Name System. Think of DNS as a contact list that helps computers find services by translating names into IP addresses. 

### IPv4 Address
Your IPv4 address identifies your computer on an IP network.
Think of it like an address that helps network traffic reach the right device. For example, you might see `192.168.1.25`.
This is a fictional example. Your actual address may look different.

### Subnet Mask
The subnet mask helps your computer determine whether another IP address belongs to its local network or whether traffic needs to be sent elsewhere.
You might see `255.255.255.0` in a typical home network example.
The main idea is that the subnet mask helps define the boundaries of the local IP network.

### Default Gateway
Your default gateway is usually your router or another network device that forwards traffic toward other networks.
Think of it like an exit from your neighborhood. When your computer needs to reach a destination outside its local network, it generally sends traffic through the default gateway.

## Step 2: Test The Default Gateway 

### Find your Default Gateway and run the test
Look at the ipconfig output from Step 1 and find the IPv4 address listed next to Default Gateway.

In the Command Prompt, type: 
`ping` YOUR-DEFAULT-GATEWAY-IP 

![Successful default gateway ping test](ping.png)

**Result:** **4 packets received, 0% packet loss. The IP responded successfully.** 

This confirms that the computer can communicate with the gateway. It does not confirm that the internet or the clinic application is working. 

## Step 3: Test External Connectivity 

In the Command Prompt, type:  `ping` 8.8.8.8. 

![External connectivity ping test](8ping.png)

8.8.8.8 is a public DNS server operated by Google. We're using it's IP address to test connectivity without relying on DNS name resolution

**Result: 4 packets received, 0% packet loss. The IP responded successfully.** 

## Step 4: Test DNS Resolution 

In the Command Prompt, type: `nslookup google.com` 

![DNS resolution test](nslookup.png)

This checks whether DNS can translate a website name into an IP address. 

**Result: The lookup returned IP addresses for `google.com`, so DNS resolution worked for this test.** 

## Step 5: Test Website Connectivity 

In the Command Prompt, type: `ping google.com`

![Google connectivity ping test](pinggoogle.png)

This tests whether your computer can reach Google's hostname and resolve it to an IP address. 

**Result: 4 packets received, 0% packet loss.** 

This means Google's hostname resolved to an IP address, and all four ping requests received replies. This confirms DNS resolution and successful connectivity to that destination. 






