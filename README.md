# Windows Help Desk Troubleshooting

Welcome! If you're learning IT support or trying to understand how to troubleshoot a Windows computer, you're in the right place.

I'm building this project to share what I'm learning as I develop my IT support and cybersecurity skills. I want to explain not just which commands to use, but what they do, why they matter, and how you can apply them in real-world situations.

Let's learn together!

## The Scenario: A Medical Clinic 

Imagine you're working in IT support at a medical clinic. An employee contacts you because they can't access an application they need for work.

Instead of guessing, let's investigate the problem and gather evidence. I'll walk you through basic Windows troubleshooting and explain each step along the way.

## Step 1: Let's Use `ipconfig'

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

## Step 2: Why Does This Matter in Healthcare IT?

Let's return to our fictional medical clinic.

An employee tells you they can't access an internal application. Should you immediately assume the network is down?

Not yet!

First, gather evidence. The `ipconfig` command helps you inspect the computer's network settings. Depending on what you find, you may need additional tests to narrow down the cause.

Remember: one command rarely tells you the whole story. Good IT support means investigating carefully, documenting what you discover, and choosing the next step based on evidence.

## Step 3: Let's Practice Explaining It

Imagine you're explaining these concepts to a teammate who has never worked in IT.

1. What information does `ipconfig` display?
2. What is an IPv4 address used for?
3. What does a default gateway do?
4. Why should we investigate before assuming the network is down?

Try answering in your own words before looking up the answers. Teaching a concept is a great way to check whether you understand it.

## What I've Learned

As I continue this lab, I'll document my observations, explain what the results mean, and share the next troubleshooting steps.

My goal is to make technical concepts easier to understand, one lab at a time.

## Healthcare IT Connection

Reliable computer access matters in healthcare because staff may need approved systems for scheduling, patient registration, and clinical workflows.

This lab uses a fictional scenario and example IP addresses. No patient information or real workplace credentials are included.
