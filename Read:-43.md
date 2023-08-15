# Sniffing and Evasion

A sniffing attack in system hacking is a form of denial-of-service attack which is carried out by sniffing or capturing packets on the network, and then either sending them repeatedly to a victim machine or replaying them back to the sender with modifications. Sniffers are often used in system hacking as a tool for analysing traffic patterns in a scenario where performing more intrusive and damaging attacks would not be desirable.


# Questions

**1. Explain a sniffing attack using non-technical terms.**

* Consider that you are in a busy café where talks are going on all around you. You note that despite not participating in the talks, one person at an adjacent table is very adept at listening to and understanding them. This person has a unique capacity for hearing and retaining everything mentioned to them around them.

* A sniffing attack is similar to that individual at the café in the digital realm. It entails someone discreetly listening to the data being exchanged between devices on a computer network, rather than overhearing talks. Passwords, private communications, and other sensitive data may be included in this. To “sniff” or intercept this information as it moves via the network, the attacker employs specialised tools.

* The attacker, like the person in the café, is able to interpret and gather the information being provided even though they do not take part in the actual talks (data exchanges). Because the attacker might access your confidential data without your knowledge, this might be pretty problematic. It would be as if your password had been revealed to someone else while you were logging into your email or social media accounts.


**2. What are the two types of sniffing attacks, and what are some pros and cons of each approach?**

* Attacks known as "active sniffing" typically involve flooding the Switch Content address memory (CAM) table with Address Resolution Protocols (ARPs) that are introduced into a network. The attacker can finally do the switch traffic sniffing thanks to the legal traffic that was rerouted.

	### Pros:
		- By actively manipulating the data being intercepted, the attacker may be able to insert malicious code or dictate what is being sent.
		- To increase the impact of their attack, the attacker can choose to target particular computers or communication routes.
		- As the attacker may compel actions and responses from the network, active attacks might produce results more quickly.

	### Cons:
		- There is a higher likelihood that security measures will be activated, or that network monitoring tools will pick up the attacker because they are actively altering network traffic.
		- Active attacks frequently leave a bigger trail than passive ones, which makes it simpler for defenders to recognise and track the attack's origin.
		- Active attacks demand more technical know-how and work because they directly alter network traffic.

* The hub is where this kind of sniffing frequently takes place. In contrast to active sniffing, a sniffing device can be directly injected into the hub in this case, making it simple to extract the data packets. Hubs aren't utilised very much these days, therefore passive sniffing assaults aren't very common.
	
	### Pros:
		- Because the attacker is merely observing rather than actively disrupting the network, passive sniffing is more difficult to spot.
		- There may be fewer traces left behind as the attacker isn't engaging with the network directly, making it challenging to spot the attack.
		- Because the attacker isn't making changes to the network traffic, there's a lower chance of triggering security alarms.
	
	### Cons:
		- Since they are unable to actively change the data being intercepted, the attacker has less control over it.
		- Although it is possible to obtain sensitive information, active approaches may be more effective at causing disruption or manipulation.
		- The success of passive sniffing may be limited in low-traffic environments because it works best when there is substantial network activity.

**3. How does encryption protect traffic against sniffing attacks?**

* Turns the data into a complicated mix of characters using a specific encryption method, making it harder to identify what data is being transferred.
* A unique key, which functions as a particular decoder, is necessary for this encryption procedure. The data must be decoded using a key that is only known to the intended receiver.
* While the network transmits the encrypted data, sniffer devices will only pick up the scrambled, unintelligible version of this data.