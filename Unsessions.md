## The schedule has now been set - please contact events@cognitect.com for any changes.

This wiki page is for Clojure/conj 2019 "Unsessions". Unsessions give you the opportunity to propose your own discussion topics and find others with similar interests. We'll have several rooms available at the conference hotel on the night of Thursday, Nov 21.

* When: Thursday, Nov 21, 7:00-10:00 pm (1-hour slots)
* Where: Durham Convention Center
* Equipment: Projectors and screens will be available in most rooms - please indicate if you need a projector or have other needs
* Add proposal or interest by: Friday, Nov 15th

| Time | Junior Ballroom B-C | Junior Ballroom A | Green Room (no AV) |
|--:|:--:|:--:|:--:|
|7:00 pm| [Micro services interaction verification](#contract-based-micro-services-interaction-verification-with-clojure) | [Tupelo Forest](#zippers-and-lenses-and-postwalk-oh-my--processing-tree-like-data-with-tupelo-forest) | _Open_ |
|8:00 pm| [Graal & Command-Line Tooling](#clojure-at-the-shell-graal--command-line-tooling) | [Toccata](#update-on-toccata) | _Open_ |
|9:00 pm| [React Native Apps](#clojurescript--react-native-apps) | [zprint](#formatting-clojurescript-source-and-data-with-zprint) | [Tending the Orchard](#tending-the-orchard) |

## Proposals

### Clojure at the Shell: Graal & Command-Line Tooling

* **Hosted by:** Jason Felice (@eraserhd)
* **Description:** If you are the sort that thinks Eclipse isn't an IDE, because _Unix_ is an IDE, come along and chat.  We'll circle up and talk about the tools we have and need at the command-line, how they work and don't, and what to do about it.  Perhaps some five-minute demos.
* **AV Neeeds:** Just something everyone can see
* **Interest:** Kim Kinnear, Rui Hayashi, Aaron Brooks, Paula Gearon, Alexandre Cisneiros

### Zippers and Lenses and Postwalk, Oh My!  Processing Tree-like Data with Tupelo Forest

* **Hosted by:** Alan Thompson
* **Description:**   Have you ever had to analyze, process, or manipulate tree-like data structures such as Hiccup, HTML, XML, or ASTs?  If so, then the [Tupelo Forest](https://github.com/cloojure/tupelo/blob/master/docs/forest.adoc) library is for you!  Tupelo Forest allows you to:

  * Easily search for tree nodes based on the path from the tree root
  * Search for tree nodes based on content
  * Limit a search to nodes in an arbitrary sub-tree
  * Find parents and siblings of a node found in a search
  * Chain searches together, so that nodes found in one search are used to limit the scope of sub-searches
  * Add, delete, modify operations on any node in the tree, or multiple nodes at once.

  Also, tupelo.forest allows one to easily find parent and/or sibling nodes, which is a powerful feature missing in most other tree-processing libraries.

  **Outline:**  We will review the Tupelo Forest library and how it works with several example problems that are hard to solve with existing tools.  We could also do some live coding with audience-suggested problems.

* **AV Neeeds:**  Projector/Screen
* **Interest (add your name here!):** Kim Kinnear, Rui Hayashi, Paula Gearon


### Formatting Clojure(script) source and data with zprint

* **Hosted by:** Kim Kinnear
* **Description:** I will briefly describe two new capabilities in [zprint](https://github.com/kkinnear/zprint) (a "pretty-printer" for Clojure(script) source and objects) that resulted from conversations at the 2018 Conj and in several community forums: "**respect-newlines**" and "**indent-only**".  My hope is to also gather input for additional capabilities that people would like to see in a source (and object) formatter. If there is interest, I can also demonstrate some useful and little known ways to use zprint to format your data structures at the REPL as well as your source. 


  It would be great to have an interactive discussion on what you would like to see in a source formatter, as well as have people ask questions about how to use zprint to do source formatting.
* **AV Neeeds:** Projector/Screen
* **Interest (add your name here!):** 

### Contract based micro services interaction verification with Clojure

* **Hosted by:** Rui Hayashi
* **Description:** I will share a little bit of the story of how and why Nubank evolved their micro service interaction verification strategy from end to end tests to a contract based one. After that I will show how we leveraged the endpoint metadata already existent on services to build the contract solution using Clojure, Plumatic Schema and Generative Testing. We will end with questions, discussion on pros and cons of the solution, and hearing the other participants experience with the problem.
* **AV Needs:** Projector/Screen
* **Interest (add your name here):**

### ClojureScript + React Native Apps
* **Hosted by:** Aaron Iba
* **Description:** There are now a few different ways to build a react-native app using ClojureScript.  We will discuss the latest techniques, tradeoffs, and share experience reports.  I can share how I'm using `react-native-figwheel-bridge` to do REPL-driven development of a react-native app.
* **AV Neeeds:** Projector/Screen
* **Interest (add your name here):**

### Update on Toccata

* **Hosted by:** Jim Duey
* **Description:** Talk about your favorite Clojure-like language that compiles to native executable. I'll show off some of the progress in Toccata (like running in the browser, type inference, etc) and discuss what I have planned for next steps.
* **AV Neeeds:** Projector/Screen
* **Interest:** 

### Tending the Orchard

* **Hosted by:** Evan Niessen-Derry (@futuro)
* **Description:** Let's find some bugs in Orchard projects (cider, etc) and move the needle on them!
* **AV Neeeds:** Projector/screen
* **Interest:**