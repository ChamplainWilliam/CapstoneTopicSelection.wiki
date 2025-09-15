**Problem Statement:** 
Medical devices people rely on every day, such as pacemakers, insulin pumps, and glucose monitors, communicate wirelessly with computers or controllers to share important health information. While this makes it easier to monitor and manage health, it also creates the possibility that someone could interfere with these devices or access their data without permission. Because these devices are used by real patients, it’s not safe or ethical to test them directly for security problems. As a result, there is a need for a safe way to study and understand potential risks so that these devices can be made more secure.

**Proposed Solution:**
The development of a Medical Device Security Analyzer (MDSA), a controlled software and hardware platform that emulates the wireless communication of common medical devices (pacemakers, insulin pumps, etc.), and simulates how they transmit and receive signals. The analyzer will generate realistic traffic patterns based on published research and standards, then allow users to launch common techniques such as replay, jamming, and spoofing within a sandboxed testbed. By observing how the emulated devices respond, researchers can study vulnerabilities without accessing real medical hardware or risking patient safety. The solution also aims to include basic logging, visualization of traffic, and a library of attack modules to create an educational and research friendly tool.

**Scope**
* Design and implementation of the emulator
* Form some attacks
* Develop system to log
* Testing

**References**
1. Center for Devices and Radiological Health. “Cybersecurity: Quality System Considerations and Premarket Submissions.” U.S. Food and Drug Administration, FDA, June 2025, www.fda.gov/regulatory-information/search-fda-guidance-documents/cybersecurity-medical-devices-quality-system-considerations-and-content-premarket-submissions. 
2. Pretz, Kathy. “New IEEE Standard for Securing Biomedical Devices and Data.” IEEE Spectrum, IEEE Spectrum, 7 Feb. 2025, spectrum.ieee.org/ieee-standard-biomedical-devices-data. 