Welcome to the FROG wiki! These documents are works in progress, and might not reflect the exact state of the code right now.

# Blog
- [FROG blog](https://froglearning.wordpress.com): FROG pedagogical scenarios, and technical and research updates
- [[Operator suggestions]]

# Research and introduction

### Videos
- [Integrating WISE simulations in FROG (9:33)](https://www.youtube.com/watch?v=-zDLN0E87YM)
- [Word selection activity (8:10)](https://www.youtube.com/watch?v=fYeSDlJabcA)
- [Pierre Dillenbourg's Keynote at EdMedia (from ~15:00 he talks about Orchestration Graphs) (35:14)](https://www.youtube.com/watch?v=vaIxFyd8noc)
- FROG talk at Virtuelle Hochschule Symposium 2018 in Lübeck, with live demo.
  - [Full talk with demo (includes both of the videos below) (35.26)](https://www.youtube.com/watch?v=MalYZwvlfM8)
  - [FROG preview and authoring system (9.47)](https://www.youtube.com/watch?v=ZjZj30SAkZg)
  - [Live script with an external helper (4.47)](https://www.youtube.com/watch?v=VMJVgh7dnZM)
  - [Slides](https://www.slideshare.net/StianHklev/frog-embeddable-tools-for-rich-collaborative-learning-lbeck)
- [Hypothesis, RSS feeds, drag and drop (4:43)](https://youtu.be/SIJ25Or_zjo)
- [External operators and semantic understanding (9:31)](https://www.youtube.com/watch?v=jI8A4Mu_qrQ)
- Learning Items 
   - [First PR ready for implementation (8:28)](https://www.youtube.com/watch?v=Zt6mkEW0XbM)
   - [First Prototype (5:00)](https://www.youtube.com/watch?v=5cSc4v9Y2P4)
- [External operators and NLP (9:31)](https://www.youtube.com/watch?v=jI8A4Mu_qrQ)
- [FROG: Rich embeddable activities for collaborative learning. EduHubDays 2018. (23:18)](https://www.youtube.com/watch?v=5IHsXCBcbaI)
- [WebRTC for group communication (0:43)](https://youtu.be/pz3c53P_IBk)
- [Embedding H5P activities in FROG (4:45)](https://www.youtube.com/watch?v=Gk5iiXqh7Tg) 
- [Prototype of FROG stand-alone activities with streaming analytics (22:03)](https://www.youtube.com/watch?v=SrBVhU-sH8k) 

#### Up-to-date
- [Installation and initial setup (3:21)](https://www.youtube.com/watch?v=QutJR7W5ib8)
- [Preview functionality (10:49)](https://www.youtube.com/watch?v=HQDD8-T4ilU)
- [How to use the graph editor and teacher orchestration view (17:25)](https://www.youtube.com/watch?v=GOsFwaKBFvs)

#### Old
- [How to create a new activity in FROG (24:30)](https://www.youtube.com/watch?v=54Fab3C1TM4)
- [8 min video showing designing and running a graph where students work on Hypothes.is annotations](https://youtu.be/ovfBWh1YveE)
- [44 min presentation at UPF in Barcelona where Stian describes his PhD thesis, and the ideas and architecture behind FROG](https://www.youtube.com/watch?v=DuLrm-9N3lQ)

### Papers
- [FROG: rapid prototyping of collaborative learning scenarios. EC-TEL, Tallinn, 12-15 September, 2017.](https://infoscience.epfl.ch/record/230014/files/ECTEL%20FROG%20Demo.pdf)
- Orchestration Graphs: Enabling Rich Social Pedagogical Scenarios in MOOCs. Learning at Scale, Boston, Massachusetts, USA, April 20-21, 2017.
  - [paper](https://infoscience.epfl.ch/record/225985/files/WiP%20paper.pdf)
  - [demo paper](https://infoscience.epfl.ch/record/225985/files/Demo%20paper.pdf)
  - [poster](https://infoscience.epfl.ch/record/225985/files/1163_Poster.pdf)
  - [short scenario video](https://www.youtube.com/watch?v=HQ9AyzLOn3Q)

## Other
- [Post](https://groups.google.com/d/msg/sharejs/N7QBY-qI2O4/EhFPxF2GAgAJ) about how we use ShareDB
- [[Redesign]] process

# Development

### Onboarding of developers
- [[Code style, testing etc.]]
- [[Development workflow and tools]]
- [[FAQ/Common problems]]

### Deployment, multi-server setup
- [[Deployment]]
- [[Dashboard processing server]]

### Specs/definitions
- [[Activity Package]]
- [[Learning Items]]
- [[socialStructure]]
- [[activityData]]
- [[ControlStructureT]]
- [[Type checking]]
- [[Type definitions]]
- [[Flow of social structure]]
- [[Headless (embedded) activity API]]
- [[Dashboards]]
- [[Versioning Activities and Operators]]
- [[Versioning Graphs]]

### Meteor tips
- [[Running two local servers in development]]

### Other resources
- [FROG architecture](https://docs.google.com/document/d/14beTl8fCJcOFTin7ICd1C5Y0EnKCdV9WDPFjaQXzP3w/edit) - this gives you a rough overview of how the different parts fit together. It does not specify APIs etc, and many details might have changed already. 
- [Chestnut Hill specification](https://docs.google.com/document/d/14QJ1M2I1_tYU4xvWwhwDUzy6sULZw0Bv0tEEqjS09gw/edit) - we have played with the idea of making a generic specification for rich interoperability of activities and operators with other learning tools, and these are sketches. So far very loose thoughts, but happy to discuss with anyone.
  - [Draft of activity API](https://docs.google.com/document/d/1LoFAYH_Q44QWADoWD5AEvhJ7ZTzm18Pv5qboAV6DNfw/edit) - further to the Chestnut Hill specification, an extremely early draft of an activity API