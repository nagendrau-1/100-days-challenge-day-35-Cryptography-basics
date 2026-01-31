# 100-days-challenge-day-35-Cryptography-basics

Cryptography basics and how weak encryption compromises data.

Cryptography Basics 

 Introduction
 
Cryptography is the foundation of modern cybersecurity.

It ensures that data remains confidential, authentic, and tamper-proof while being stored or transmitted over networks.

This guide explains core cryptography concepts in a simple, beginner-friendly way — perfect for students, pentesters, and security enthusiasts.

Goals of Cryptography

Goal	Description

Confidentiality	Only authorized users can access data

Integrity	Data cannot be altered without detection

Authentication	Verify the identity of users/systems

Non-Repudiation	Sender cannot deny sending the message

Basic Terminology

Term	Meaning

Plaintext	Original readable data

Ciphertext	Encrypted unreadable data

Encryption	Converting plaintext into ciphertext

Decryption	Converting ciphertext back into plaintext

Key	Secret value used in encryption/decryption

Types of Cryptography

1️ Symmetric Encryption

Description

Uses the same key for encryption and decryption. It is fast and efficient but requires secure key sharing.

Flow

Sender → Encrypt (Secret Key) → Ciphertext → Decrypt (Same Key) → Receiver

Popular Algorithms

•	AES

•	DES

•	3DES

•	Blowfish

Pros & Cons

 Fast
 
 Key exchange risk
 
2️ Asymmetric Encryption

Description

Uses a pair of keys:

•	Public Key → Encrypt

•	Private Key → Decrypt

Flow

Sender → Encrypt (Public Key) → Ciphertext → Decrypt (Private Key) → Receiver

Popular Algorithms

•	RSA

•	ECC

•	Diffie-Hellman

Pros & Cons

 Secure key exchange
 
 Slower than symmetric encryption
 
3️ Hashing (One-Way Cryptography)

Description

Converts data into a fixed-length hash value that cannot be reversed.

Example

Password → Hash → 5f4dcc3b5aa765d61d8327deb882cf99

Use Cases

•	Password storage

•	Data integrity checks

•	Digital signatures

Common Hash Algorithms

•	MD5 (Weak)

•	SHA-1 (Weak)

•	SHA-256 (Strong)

•	bcrypt (Recommended)

Real-World Applications

Technology	Purpose

HTTPS	Secure web communication

VPN	Secure network tunnels

Login Systems	Password protection

Digital Certificates	Website authentication

Blockchain	Secure transactions

Security & Pentesting Perspective

What to Test

•	Weak encryption algorithms (MD5, DES, SHA1)

•	Improper TLS configuration

•	Missing HTTPS

•	Hardcoded cryptographic keys

•	Weak password storage

Learning Path

Beginner

•	Learn AES, RSA, Hashing, TLS/SSL

•	Understand encryption vs hashing

Intermediate

•	Practice OpenSSL

•	Use Burp Suite & TryHackMe Crypto Rooms

Advanced

•	Study MITM attacks

•	Hash cracking techniques

•	TLS misconfigurations

 How Weak Encryption Compromises Data
 
A Beginner-to-Intermediate Guide for Cybersecurity & Pentesting

Introduction

Encryption is meant to protect sensitive data from unauthorized access.

However, when weak encryption is used, attackers can intercept, decrypt, modify, or steal data with minimal effort.

This guide explains how weak encryption compromises data, real-world attack scenarios, and what security testers should look for.

What is Weak Encryption?

Weak encryption refers to:

•	Outdated or broken algorithms

•	Short or predictable keys

•	Poor implementation

•	Hardcoded or exposed keys

•	Improper TLS/SSL configuration

These flaws make it easier for attackers to break confidentiality, integrity, and authentication.

Security Principles at Risk

Principle	Impact of Weak Encryption

Confidentiality	Attackers can read sensitive data

Integrity	Data can be modified in transit

Authentication	Fake systems can impersonate real ones

Non-Repudiation	Actions can’t be reliably verified

1️ Data Interception (Man-in-the-Middle Attacks)

Scenario

If a website uses HTTP or weak TLS, attackers can intercept traffic between the user and the server.

Example

User → Login Request → Attacker → Server

Impact

•	Credentials stolen

•	Session tokens hijacked

•	Private messages leaked

Tools Used

•	Wireshark

•	Burp Suite

•	Ettercap

2️ Cracking Encrypted or Hashed Data

Weak Methods

Algorithm	Risk

MD5	Easily crackable

SHA-1	Cryptographically broken

DES	Small key size

Short AES Keys	Brute-force feasible

Attack Flow

Encrypted Data/Hash → Dictionary/Brute Force Attack → Original Data

Impact

•	Password recovery

•	Database compromise

•	Account takeover

3️ Data Tampering (Integrity Failure)

Scenario

Without proper encryption and integrity checks (HMAC, TLS MAC):

•	Attackers modify data in transit

Example

Transfer Amount: ₹1,000 → Attacker → ₹10,000

Impact

•	Financial fraud

•	Fake transactions

•	Corrupted system data

4️ Impersonation & Phishing

Cause

Weak certificate validation or self-signed certificates allow attackers to:

•	Create fake websites

•	Trick users into entering credentials

Impact

•	Credential harvesting

•	Malware distribution

•	Brand reputation damage

5️ Database Breaches & Password Leaks

Weak Storage Example

Password → MD5 Hash → Stored in Database

Strong Storage Example

Password → bcrypt + Salt → Secure Hash → Stored

Impact

•	Mass password cracking

•	Credential stuffing attacks

Real-World Consequences

Sector	Damage

Banking	Financial theft

Healthcare	Patient data leaks

Businesses	Legal penalties, loss of trust

Individuals	Identity theft

Common Weak Encryption Mistakes

Mistake	Risk

Using HTTP instead of HTTPS	Traffic sniffing

Using MD5/SHA1	Fast hash cracking

Hardcoded keys in source code	Key exposure

Weak TLS versions (1.0/1.1)	MITM attacks

No salting for passwords	Rainbow table attacks

Pentester’s Checklist

What to Test

•	TLS/SSL versions and cipher suites

•	Weak encryption algorithms

•	Password hashing mechanisms

•	Hardcoded API keys or secrets

•	Certificate validation issues

Tools

•	Nmap (SSL scripts)

•	Burp Suite

•	SSLScan

•	OpenSSL

Learning Path

Beginner

•	Understand encryption vs hashing

•	Learn AES, RSA, TLS basics

Intermediate

•	Practice MITM attacks in labs

•	Learn hash cracking techniques

Advanced

•	TLS misconfiguration testing

•	Cryptographic implementation flaws

#CyberSecurity 

#Cryptography 

#Encryption

#EthicalHacking

#Pentesting 

#InfoSec

#BugBounty 

#SecurityT

#Encryption 

#Hashing

#BugBounty

#TryHackMe

#SecurityLearning

Academy :SKILLSUPRISE

Mentor: Manojkumar Koravangi

