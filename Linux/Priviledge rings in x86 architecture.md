Source: https://medium.com/@ciber.jc.ss/what-are-the-rings-of-the-x86-architecture-fb66322358e0

![](../assets/Pasted%20image%2020270102115719.png)

Protection rings are hierarchical levels or layers of conceptual privileges within a computing system’s architecture. They range from the most privileged zones of the processor (more trusted) to the least privileged (less trusted).

In most architectures, ring 0 is the most privileged level and directly interacts with hardware like the CPU and memory. 

Protection rings safeguard data from failures and malicious behaviors, separating sensitive programs, such as those in the kernel, from user programs. 

For instance, a program in a memory zone assigned to ring 3 cannot access a memory zone assigned to ring 0 without permission. This prevents a malware, executing as a user program in ring 3, from having privileges like accessing the webcam or microphone, functions reserved for ring 0. Programs like web browsers, sound recorders, or video recorders running in lower privileged rings must request hardware access, managed in lower-numbered rings.

The x86 architecture has 4 security rings for historical reasons:

Ring 0 corresponds to the most privileged level, while ring 3 is the least privileged. However, modern x86 operating systems typically ignore the segmentation mechanism and reduce protection to only 2 rings: ring 3 and ring 0. This simplification is for programming efficiency, utilizing only a security bit.

