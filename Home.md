They’re Coming for Your Tools: Active Intrusion Prevention through Creative Packet Injection

This talk is about using tailored packet injection as an active mitigation strategy against commonly available attack tools and techniques. Network security professionals can use the software written during the course of this research on cheap lightweight (even embedded or virutal) hardware to protect themselves against real world attack scenarios. Other security solutions around these themes are possible, and we are continuing to add to this collection. We hope to inspire others to take this approach and develop more affordable yet effective security solutions.

Passive (or mostly passive) intrusion detection and prevention systems have been around for decades. However, these systems can be computationally intensive and their responses rarely go very far. We have implemented methodologies for detecting and disrupting common attacks by generating tailored network traffic. Unlike most expensive “magic box” solutions, lightweight programs targeting real world attack techniques can improve security by using inexpensive embedded hardware.

In order to demonstrate the potential for active detection and mitigation techniques, we have developed a number of small applications that administrators can use to defend their network environments. These techniques include a method for not only detecting the use of the Metasploit Framework’s Meterpreter control channel but also “hijacking” shells from compromised hosts. We have also created a similarly small active packet injection response to NBNS/LLMNR injection attacks, such as the attacks made popular by the “Responder” script. Our solution broadcasts name queries for non-existent hosts and waits for responses from malicious servers attempting MiTM attacks. Finally, we have two methodologies for detecting and/or complicating common attacks against wireless networks, including “karma” attacks where malicious APs are configured to masquerade as legitimate users’ APs. The other active wireless attack mitigation strategy injects false handshakes into the out-of-band wireless data stream in order to complicate the malicious sniffing of wireless “handshakes”. 


Outline

Introduction
	We are using packet injection to defend networks 
	Administrators can seek and (often) destroy popular attack methodologies
	Intrusion Prevention Systems are too passive

Compact Solution
	All of these examples were written to have a small footprint so they can run on 
		Embedded systems
		VMs
		Old hardware
	Protecting your network does not necessarily involve buying a $50,000 “magic box”

How this approach can help you:
	Do you want to seek out AND disrupt active MiTM attacks?
	Do you want to take other people’s Meterpreter shells?
	Do you want to make password cracking less effective without having to convince users not to hurt themselves?

How is this approach different (go beyond just alerting):
	IDS/IPS systems have been around for a while, but responses (if they exist) are primitive
	Tailored responses based on observations of actual attacks can provide even more protection
	Detection based on active network activity can find attacks before tradition IDS/IPS systems

Our Assumptions:
	Many attackers use common software and attack techniques
		Lots of people use Metasploit (apparently, APT28 included)
		Lots of people use other simple/effective/canned methodologies and tools
	The associated methodologies, like many common MiTM attacks, are detectable
	Tailored responses can promote security	
		We can safely go much further than current IDS/IPS solutions with little cost

Why use defensive packet injection?
	It’s effective
		compromise malicious back channels
		frustrate attackers by adding bogus hashes
		detection!
	It’s lightweight (expensive hardware not necessarily needed)
	
Example: Communication Channel Takeover
	Meterpreter sends static datagrams that are easily identified
	It requires compromised machines to run unvalidated/unsigned code
	We use a TCP overlap to successfully insert shellcode to hijack the control channel
	Gaining a remote shell not only alerts to the compromise, but makes it difficult for users to deny

Example: NBNS/LLMNR Spoofing Detection/Disruption
	We generate NBNS/LLMNR queries to identify MITM attempts
	The listener host usually collects NTLM hashes, so we inject false hashes (and alert admins)
	Password cracking is computationally expensive, so injecting hashes promotes security by making password cracking harder
	
Example: Response to Wireless Attacks Part 1
	Software generates probe requests to identify “karma” APs by their responses
	Malicious APs are still APs with their own LANs
	These LANs can be disrupted and/or disabled to protect legitimate users

Example: Response to Wireless Attacks Part 2
	Attackers who want to recover WPA2 passwords must sniff handshakes between APs and hosts
	The generation of fake handshakes compromises password cracking efforts
	A flood of bogus handshakes makes real ones harder to find and crack

Conclusions
	Common real world attack techniques are easy to identify, and you can stop them with little investment.
	Creative packet injection can allow administrators to target these attackers effectively and with relatively few computational resources (all of these programs are small enough to run on embedded systems!).
	Active packet generation and responses provide a path toward the improvement of IDS/IPS technology
	




Attendee Takeaways

1) We provide real world strategies and software that enable security professionals to “turn the tables” and actively target attackers.
2) These active detection and tailored response techniques can enhance IDS/IPS technology, which has been somewhat stagnant in the previous decade
3) This research has added value to penetration testers by demonstrating that people who use canned software really need to improve their techniques.
4) Effective security solutions can be simple and inexpensive. Not every new technology has to come in a $20,000 metal box.
5) Many of the attendees will be penetration testers. There are a lot of LOLs when pen tester target fellow pen testers.

What’s new:
1) We've implemented a MiTM attack against Meterpreter, which includes remote code execution on compromised hosts. You can steal other people's shells (defensively). 
2) We've implemented new methodologies for detecting and disrupting common MiTM attacks. 
3) We're targeting password cracking more generally by targeting popular software that collects hashes.


Special Requirements:
I want to demonstrate the techniques, but I will most likely use recorded demos after explaining what happens on the network. Otherwise, I believe we should we should be fine.

For Review Board Only:
The specifics for the Meterpreter MiTM/RCE are here:
Meterpreter requires compromised hosts to run unvalidated code during the staging process. We detect the initiation of the staging process by identifying static signatures that exist in several popular payloads. We then use packet spoofing to insert our shellcode into the TCP stream. The compromised host then executes the shellcode and sends the console user a shell instead of the attacker, whose Meterpreter session simply hangs and appears unsuccessful. Although there are IDS signatures for this (snort has published signatures for various payloads), we go beyond detection and enable the compromise.

Wireless and LLMNR/NBNS Mitigations:
The "karma" attack and  LLMNR/NBNS detection/mitigation strategies both involve creating queries that we hope the attacker's software will respond to. Once those responses are detected, various mitigation strategies are deployed, including the submission of password hashes or flooding (depending on what the console user wants to do).


