


# Introduction
Acoustic Side Channel Attacks are attacks that exploit sounds emitted from devices in order to potential eavesdrop on sensitive information, such as keystrokes, posing major security risks. This review will focus on the two major sources that fuel this research: Zhuang, Zhou, & Tygar (2005) and Taheritajar & Rahaeimehr (2024), contextualizing their contributions and their limitations within the broader ASCA landscape.

Research on acoustic side channel attacks has been 

## Keyboard Acoustic Emanations
The work of Zhuan, Zhou, & Tygar (2005) was a piece that pioneered the study of keyboard sounds and what it could mean to physical security vulnerabilities. In their research, they proved that the clacks of a keyboard could be captured and analyzed in an effort to piece together what the subject had typed. They did this by recording keystrokes with basic microphones and running that sound through various signal processing techniques in order to isolate the keystrokes. They also used machine learning algorithms, which was decently accurate in knowing what key was pressed.

This study did have limitations though, as it only focused on certain keyboard models and ways of typing, which caused the research to face some scrutiny on the broader applications of the work. In addition to that, the research did not take into account different outside factors like background noise or any changes in typing behavior.

In addition to this, research by Asonov and Agrawal demonstrated that the unique acoustic signatures of individual keys could be captured with relatively inexpensive equipment—a basic microphone—and analyzed to infer keystrokes. Their methodology involved:

- **Signal Processing Techniques:**  
  They isolated keypress sounds from background noise and overlapping signals.
  
- **Machine Learning:**  
  Early algorithms were employed to correlate the captured acoustic patterns with specific keys, proving that even subtle variations in sound could be used to reconstruct typed information.

This foundational work was crucial in showing that physical security is not just about electromagnetic or software-based vulnerabilities; even the sound of a keystroke can leak confidential information. However, like later studies, it faced limitations such as:

- **Hardware Specificity:**  
  The experiments were often confined to specific keyboard models and controlled environments.
  
- **Environmental Constraints:**  
  The work did not fully account for real-world challenges like diverse background noise or varied typing behaviors, issues that subsequent research would aim to overcome.

## Improving Acoustic Side-Channel Attacks on Keyboards Using Transformers and Large Language Models

One of the best and most useful sources we have found is "Improving Acoustic Side-Channel Attacks on Keyboards Using Transformers and Large Language Models" by Jin Hyun Park, Seyyed Ali Ayati, and Yichen Cai. Their work goes over their methods of utilizing AI when it comes to creating the means to execute an effective ASCA. This paper mainly builds upon prior knowledge, and applies current technology to past methodology. Having said that, there are many useful tidbits here that will help us immensely in our own research such as training the AI to notice and correct typos.

## Modern Day Typing Pattern Analysis
Taheritajar & Rahaeimehr (2024) expanded Acoustic Side Channel attack research by using today's tools and modern day machine learning to further expand on the subject and hopefully break new ground. Their work included background noise as well as as different typing rhythms and even inter-key latency. This addresses the earlier study's hardware limitations. However, there are still some some gripes you could make with the research as as it did not anticipate someone intentionally changing their typing pattern. 

## Advancements in Research: Expanding the Scope of Acoustic Threats
The evolution from Zhuang et al. (2005) to Taheritajar & Rahaeimehr (2024) reflects certain trends in the research of Acoustic Side Channel Attacks:

**Method Changes:** Signal processing has made way for AI to be the primary driver of this research

**Expanded Scope:** Instead of isolated subjects, modern research has shifted towards a more uncontrolled environment.

**Technological advancements:** Keyboards have become more stylized and have different switches that emit different types of sound, this could affect how the AI perceives the sound

Sound based attacks have also been explored in the Brad Smith's 2010 DEF CON 18 talk. In this talk, Smith showcases how audio signals can be manipulated to induce different psychological effects on a recipient. This aligns with the subject of ASCAs by demonstrating how sound can be exploited in unexpected ways in order to impact security.
## Conclusion:
While Zhuang et al. (2005) laid the groundwork for Acoustic Side Channel Attacks and Taheritajar & Rahaeimehr (2024) advanced real-world applicability, critical gaps persist. These include unaccounted for user behavior, and mitigation strategies. Future research must address these challenges, mirroring calls in other fields (like digital forensics) for updated tools and standards to attempt to counter changing threats. 

Looking beyond keystrokes, Smith’s work suggests that maliciously crafted audio could also be used as an attack vector, influencing perception or behavior in ways that compromise security. This raises the question of whether future ASCA research should also consider not just passive eavesdropping, but active audio-based manipulation as a potential cybersecurity threat.

## References

Zhuang, L., Zhou, F., & Tygar, J. D. (2005). Keyboard Acoustic Emanations Revisited. Proceedings of the 12th ACM Conference on Computer and Communications Security.

Taheritajar, A., & Rahaeimehr, R. (2024). Acoustic Side Channel Attack on Keyboards Based on Typing Patterns. 

DEFCONconference. (n.d.). YouTube. https://www.youtube.com/watch?v=hD8xBAEsIV8 

Kneusel, R. T. (2021). Practical deep learning: A python-based introduction. No Starch Press. 

Asonov, D., & Agrawal, R. (2004). Acoustic Keyboard Emanations. https://web.eecs.umich.edu/~genkin/teaching/fall2019/EECS598-12_files/kbdacoustic.pdf 

Park, J. H., Ayati, S. A., & Cai, Y. (2025, February 18). Improving acoustic side-channel attacks on keyboards using Transformers and large language models. arXiv.org. https://arxiv.org/abs/2502.09782 

