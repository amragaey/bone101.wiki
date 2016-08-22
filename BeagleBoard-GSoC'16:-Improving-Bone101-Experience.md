**Hi, my name is Amr Ragaey!**

This project is a part of Google Summer of Code 2016 under the organization BeagleBoard and is aimed to improve the experience of Bone101 to make the most use of it to be friendly to novice developers. The project is mainly divided into two phases, the first is the re-implementation of BBUI (Beaglebone User Interface), and the second is to run Python scripts in bone101 pages. There are two other low-priority phases; the initial one which includes some fixes and debugging, and the last one was to propose an idea of launching Bone101 examples in Cloud9 IDE.

**Mentors** : Jason Kridner, and Alexander Hiam.

* elinux: http://goo.gl/zsgjT4
* mailing list: https://goo.gl/HftHUL
* IRC channel: #beagle-gsoc
* IRC nickname: amragaey
* email: amragaey@gmail.com

***

## Phase 0 : Debugging html-proofer & fixes and updates 
I started the project by debugging html-proofer and fixing some issues with project files to get Travis build successful. A part of my proposal was to provide some fixes and updates to old libraries in bone101, and through that week I managed to fix the errors appearing in html-proofer and do some updates, here are some of the fixes done: [#1e91d1d](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F1e91d1d9e3635dc97a246b12e52b21e52d64d303&sa=D&sntz=1&usg=AFQjCNGXQL0QdD9J8YfbImGy3U42e3hlQg), [#22dc022](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F22dc022a431868cbf7d75534fb6c3bd3cd37ef99&sa=D&sntz=1&usg=AFQjCNEbEBvEMYqT40KofUwUpluedYTyAw), [#077a03a](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F077a03a5697ddf59ef8be96507179ad836724e24&sa=D&sntz=1&usg=AFQjCNGPV0Telut2p3k8oj3hgAlkVfd9Ww), [#7049d1c](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F7049d1c91c1649d268c8be8fc883228dd6cb0348&sa=D&sntz=1&usg=AFQjCNGko2xPKQ_7PXCuGna8OH3AMEbtWA), [#847df9e](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F847df9e50b9d0603ab0106ebf870aa2b593a815f&sa=D&sntz=1&usg=AFQjCNGqh-xNRN1syhkJrdUrqNOIutvo-Q), [#d65aee8](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2Fd65aee88e292121739a9888fe6c626a12659fde7&sa=D&sntz=1&usg=AFQjCNFchOCjEEeyuPYnHwLUggCjMVW5Ag), [#aaea8c8](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2Faaea8c8feb64dd4c85c638dfed5414943ce5cdb8&sa=D&sntz=1&usg=AFQjCNF6k2jdOmVBxjzM0cy1yJq9UJRPWA), [#b0b6bdb](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2Fb0b6bdb6177547afafd53da003ecadb69ab0b36e&sa=D&sntz=1&usg=AFQjCNG2OBtkdAiESlsFD_5oWGV74Aq3qw), [#c0a0127](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2Fc0a01275a1f1c248aef6013a167601bae84361f7&sa=D&sntz=1&usg=AFQjCNEw4irsEvdDglBYyaqdKJJq7EIrpQ), [#64f86b9](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F64f86b9ceafadf0f707a0efe18387e2d0daf291a&sa=D&sntz=1&usg=AFQjCNFBG1HhxUBNQ1vn-_I6lBxvwYOf2A).
This fixes made me going deep with project files understanding the role of each directory and file, and I was happy to enhance some of html code by writing a module for breadcrumb that it can be used with BoneScript examples. 
* Here’s what got merged by Jason Kridner : https://github.com/jadonk/bone101/pull/38

***

## Phase 1 : Re-implementation of BBUI
The new structure is separated into four main objects : Canvas, UI, Events, and Hardware. The first thing was to draw the missing elements and re-position objects, then I went on the BBUI scenario as implemented in the old design. I want to say that even I got stuck many times with BBUI at first, but I was happy to get into the code, see things work, writing patches and change states. The final integration of components made me more confident toward the current implementation. Thanks for Jason to provide state diagram and code reviews.

![BBUI](http://i1064.photobucket.com/albums/u367/Amr_Ragaey/beaglescrrentshot_zpstkixpoun.png)
Figure: Screenshot of Final BBUI Progress


### Here what I managed to do
*Drawing time&volt graph with proper scaling into the bonecard and redefine old positions of objects [#3c6ed84](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F3c6ed84f23c489652aebe3f4807f50d5c5db3333&sa=D&sntz=1&usg=AFQjCNEMeONXP-9EfMTqKeyNz0REB-QUdQ)
*Fixing welcome area dimensions, and editing voltage precision [#96b761b](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F96b761b6c170ea716e35a36a3775a06144ec4367&sa=D&sntz=1&usg=AFQjCNEZe_ZiY0g7IvGvZBh9nJAb-0IXCg).
*Adding graph objects “play, stop, zoom in, zoom out” and write the function to draw each one into the graph. [#3eab6b7](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F3eab6b7f73e737e28b56f255b9072f88cc350dcd&sa=D&sntz=1&usg=AFQjCNH5oATjGYdRyUerBdOBeIAgJpvfyQ)
* Re-scaling time&volt graph to fit more within the white space [#dd369fc](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2Fdd369fc6fd6588712848a6d336e74696d9576f28&sa=D&sntz=1&usg=AFQjCNGP7aMyHJVqBDgmxgMHGT8JDZug6w)
* Adding new functions [#ea518b8](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2Fea518b81db8a057b3ede8cd3be9d6599e545ad1e&sa=D&sntz=1&usg=AFQjCNF0_Q1UGYNL-S0IlVOlAoVtYJ22ig)
 * A function to test each pin in the beaglebone image.
 * A function to test each probe on the graph area.
 * A function to remove the button from graph when user doesn’t select the right pin.
 * A function to push new created button into probes array.
 * A function to clear the effect of ‘dragging new buttons into graph’.
 * A function to print the warning text for user to select the proper pin for different buttons.
 * A function to clear beaglebone active canvas drawings to avoid duplicates on Events.
* Adding graph lines colors beside time&volt axis [#2e02c85](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F2e02c85ecc94eb40eaf565dcbc547bca5fc8d8ee&sa=D&sntz=1&usg=AFQjCNEDry9vD6T8XvdBSI5oe_E2VTaZPA).
* Adding on/off object to buttons [#1f42c49](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F1f42c4943d23730907fac5d458f2afc5dc499165&sa=D&sntz=1&usg=AFQjCNFUQx9D9tCUCyrhcwOJWgtkTWseAA).
* Drawing on/off button objects to the active probes. [#c3f6b79](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2Fc3f6b79f79371f68f6fa4e83932399c8ee288cbc&sa=D&sntz=1&usg=AFQjCNGl6_j-gXHYma5esfFVG3ombqWCxw).
* Create bar object that creates the bar, draw it, test each bar on graph, and test the slider itself on the bar. [#fb1916b](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2Ffb1916b05c98c803f34103fd6c885166a162b4f1&sa=D&sntz=1&usg=AFQjCNFzHibo954eqYVqQtI1lVh_nSQQ1g).
* Adding hover effect on pins after dragging button into graph. (pins of probe) [#92d4845](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F92d484588ce1cff6e78583c0f7d43c6d4343bda7&sa=D&sntz=1&usg=AFQjCNGMqaJlpTDX3-Rq03PDcKKvbGP2Qw).
* Writing a hover functions for pins to be highlighted on mousemove events [#dd78a1c](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2Fdd78a1cc1da5816a8a25ff8f3c95d3f9cc416390&sa=D&sntz=1&usg=AFQjCNE9i18vfcSYPps60ylTrsZMak8Vfw).
* Adding pin names on active probe while hovering [#e961c02](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2Fe961c0257fe62f060b521b4d8b674944c7e9aaa0&sa=D&sntz=1&usg=AFQjCNGlATet35gEwCwCwlyaxd4CrD_28g).
* Adding wires, on/off button, slider for LEDs probe [#16c2206](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F16c22064861a1b3b7f7a14d7f6ee3668d7cecc66&sa=D&sntz=1&usg=AFQjCNGMZNbzTt2YfP30J4ya7VQpWP_LFg).
* Adding wires, on/off button for analog probe [#b29267b](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2Fb29267bb16a47218bd7cfbe9d193144ed8382b97&sa=D&sntz=1&usg=AFQjCNErMeK22N-wrlMMOyTtPcMVUuYBUw).
* Adding wires, on/off button, slider and conditions for digital menu probes [#0267c21](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F0267c217016718500b4e0abcb71f514bd20a3a5e&sa=D&sntz=1&usg=AFQjCNEfvGOyoxWWf1n6gp2hrDQWLX3x8Q)
* Merging new variable names, and adding slider bar functionality [#b59b21c](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2Fb59b21c4e7ef004df6e8b9f7fbae86ab9fcfb4aa&sa=D&sntz=1&usg=AFQjCNEns_hG4aZNCLFGlQegzXjQXAUyVA)
* Fixing digital buttons pin hovering without menu (old bug) [#16f0775](https://github.com/amragaey/bone101/commit/16f077544705265254b1bf639557fd5e9a84c442), [#1fa9fe4](https://github.com/amragaey/bone101/commit/1fa9fe460b8ef8df5669b812862485b128cd45dd)
* Clean up an up and adding comments [#9c850e4](https://github.com/amragaey/bone101/commit/9c850e4cd1720286a4951cdc67fb69b78b949a8f)
* Fixing some issues/bugs [#50cf454](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F50cf454e5628c92d70146bfd04c7fbc18d9a001c&sa=D&sntz=1&usg=AFQjCNGnZhXm-vGQU05I3zzB6J2ImdaRGA), [#27a9b66](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F27a9b66789f73d460326563c10f6e7b64e8d62b0&sa=D&sntz=1&usg=AFQjCNH5VvblOKhMDVh1khPxCS6YImiNGw), [#5ba70b8](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F5ba70b81bc01372a102c245f3fe53197842d0c98&sa=D&sntz=1&usg=AFQjCNHxLQM6F5Cm7o6ol8gCdCxU5DXUFg), [#5081995](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F5081995ef91c15b7cd1f30711b405e327befadc2&sa=D&sntz=1&usg=AFQjCNGHNcTP6V3jBFfs2pE-M8KoBm5x2g), [#1d5ef08](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F1d5ef085d6ad0c14e8e06b1a998884c7bbe90aa2&sa=D&sntz=1&usg=AFQjCNE71djnnmqO6rKIH_UJKDIPzNu9yA), [#20b21d8](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F20b21d83eb2165e01bbede051796b3d70df60b19&sa=D&sntz=1&usg=AFQjCNExErX2mpDiXa1XeiW2IW8Di7a-4Q), [#16c49cf](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F16c49cf666d0056165bf1b3c9598a7de13d706d9&sa=D&sntz=1&usg=AFQjCNEMLBIzQ9RT91uI9kRMsixoF7H7pg), [#94e352a](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2F94e352a46d05d22258ecfb19bf972a2456cf17f4&sa=D&sntz=1&usg=AFQjCNEyP57QdvfDl7EM7Nf7XW7FQjJkYA), [#480a1e0](https://github.com/amragaey/bone101/commit/480a1e051331cb6362b8094e4ce6a6335a87dae3)

**Pull Requests**: [#42](https://github.com/jadonk/bone101/pull/42), [#44](https://github.com/jadonk/bone101/pull/44), [#46](https://github.com/jadonk/bone101/pull/46)

### Not Done / Future Work:
* Fixing “one slider bar” issue; the slider bar works for the active probe only, if a new probe created it becomes active and previous slider bar functionality is blocked. reference commit [#b59b21c](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Famragaey%2Fbone101%2Fcommit%2Fb59b21c4e7ef004df6e8b9f7fbae86ab9fcfb4aa&sa=D&sntz=1&usg=AFQjCNEns_hG4aZNCLFGlQegzXjQXAUyVA)
* Adding on/off button functionality; the onOff switch functionality is not yet ready, simply this functionality could be implemented by checking the state of onOff switch by the function 'probe.onOfftest' and toggle state on click event. reference code: [1](https://github.com/jadonk/bone101/blob/gh-pages/Support/bone101/UI/bbui.js#L1196-L1198), [2](https://github.com/jadonk/bone101/blob/gh-pages/Support/bone101/UI/bbui.js#L1600)
* Adding Hardware part, that includes communication between Beaglebone and BBUI through socket calls. [reference code](https://github.com/jadonk/bone101/blob/gh-pages/Support/bone101/UI/bbui.js#L64-L90)
* Enhancing state diagram.

### Demo (Video)

[![BBUI Demo Video](http://i1064.photobucket.com/albums/u367/Amr_Ragaey/bbui-video_zps6lamly7k.png)](https://youtu.be/8IWdSA3ClZE)
### Links

* BBUI: http://amragaey.github.io/bone101/Support/bone101/UI/
* BBUI Document: https://github.com/amragaey/bone101/blob/gh-pages/Support/bone101/UI/README.md
* State-Diagram: http://jadonk.github.io/bone101/Support/bone101/UI/fsm/
* GitHub Repo: https://github.com/amragaey/bone101/
* Commits list of Phase 0&1: https://github.com/amragaey/bone101/commits?author=amragaey

***

## Phase 2 : Python Integration to bone101
Kindly refer to the wiki page of my forked Bonescript repository on this link:
https://github.com/amragaey/bonescript/wiki/GSoC'16-Bone101:-Python-Integration-Phase

***

## Phase 3 : Cloud9 IDE
This phase was investigated in the beginning and found out that it’s not possible to view and run bone101 examples in Cloud9 IDE. The only thing that is available in Cloud9 API is to create a button that could open specific URL in the IDE, that could be the bone101 example page, but there will be no direct communication between the page examples and cloud9 runner. Therefore, there’s no implementation done in this phase.

***

## Conclusion
I would like to thank my mentors, specially Jason Kridner who gave me this wonderful opportunity. This project not only exposed me to write code but also taught me a lot about the processes involved in real world software development, I will be available to continue what I missed after GSoC, I also hope to continue being associated with BeagleBoard.org and keep contributing to open source software development.