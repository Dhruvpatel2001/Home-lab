# Home-lab

🏠 Cybersecurity Home Lab

A personal cybersecurity home lab for building, testing, and experimenting with operating systems, networking, virtualization, security tools, and defensive/offensive security techniques in an isolated environment.

The lab serves as a controlled environment where I can safely experiment with technologies and security concepts without affecting production systems.

🖥️ Lab Overview

The current lab consists of multiple virtual machines and systems running different operating systems.


<img width="2878" height="1112" alt="image" src="https://github.com/user-attachments/assets/2f2c9f5f-619d-4db6-a273-c1bf59518d22" />

Figure 1: Home Lab Environment

The current environment includes:

🐧 Linux distributions and security-focused environments

🪟 Windows 11

🖥️ A dedicated server environment

🌐 Virtual networking between machines

🔐 Security testing and monitoring environments


The purpose of having multiple operating systems is to simulate a small enterprise environment where different machines can communicate with each other and where security controls can be configured, tested, and monitored.

🎯 Objectives

The main objectives of this home lab are:

Learn and experiment with virtualization
Understand Linux and Windows administration
Build practical networking knowledge
Practice offensive security techniques in a controlled environment
Practice defensive security and threat detection
Experiment with SIEM and logging solutions
Analyse network traffic
Test security configurations and hardening techniques
Develop and test cybersecurity tools
Reproduce vulnerabilities in isolated environments
Document security experiments and findings
🏗️ Current Architecture

The lab is being developed around the following architecture:

                    ┌─────────────────┐
                    │     Network     │
                    │     Gateway     │
                    └────────┬────────┘
                             │
                 ┌───────────┴───────────┐
                 │                       │
          ┌──────▼──────┐         ┌──────▼──────┐
          │ Linux VM(s) │         │ Windows 11  │
          │             │         │     VM      │
          └──────┬──────┘         └──────┬──────┘
                 │                       │
                 └───────────┬───────────┘
                             │
                      ┌──────▼──────┐
                      │    Server   │
                      │             │
                      └─────────────┘

The architecture will evolve as additional security infrastructure is introduced.

🧰 Technologies & Tools
## Virtualization

Proxmox VE

Virtual Machines

Virtual Networks

Containers

## Operating Systems

Linux

Ubuntu

Windows 11

## Security-focused Linux distributions

Networking

TCP/IP

DNS

DHCP

SSH

HTTP/HTTPS

VLANs

Firewalls

## Network segmentation

Security

Wireshark

Nmap

Burp Suite

Scapy

SIEM

Log analysis

Threat hunting

Vulnerability assessment





