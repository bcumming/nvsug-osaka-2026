# NVSUG Osaka 2026

BoF title "How to keep up with AI's rapid transformation?"

## Themes

Key differences between AI and HPC audiences:

- AI researchers have less "HPC knowledge" than HPC users
    - accessing scale out infra for the first time
    - less knowledgable
- They use different software: Big Python focus
- Software iteration cycles are much faster
    - most HPC users refresh their software installation less than once a year 
    - AI users update the packages that they use constantly: installing a new version of PyTorch once a year is not going to cut it
    - Building a coherent AI software stack
- You need to 

Vendor relationships matter

- we are lucky: NVIDIA dev techs provide us
    - have a workflow for getting engineers onto your system
    - I managed a project that had access to key systems: eventually I shared the ability to add users with our NVIDIA point of contact
    - remember that the vendor often does not have a large system with the same configuration as yours to test internally

New hardware needs new system software

- provide a list of issues/problems that we encountered that were addressed with newer driver and kernel
- takeaway: hardware that implements novel features, e.g. coherent HBM+LPDDR numa, require 
- Alps is a Cray EX system: HPE provides Suse and refues to test and provide more recent NVIDIA drivers that what SUSE provides
    - Daint today: 550.54.15
