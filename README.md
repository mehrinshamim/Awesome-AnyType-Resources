<p align="center">
  <br>
  <img width="400" src="./resources/anytype-logo.png" alt="logo of vue-awesome repository">
  <br>
  <br>
<p style="text-align:center; border:1px dotted #333; padding:0.5rem">Meet Anytype: Private, local, p2p computing. Available on Mac, Windows, Linux, Android & iOS</p>
</p>



## Awesome AnyType Resources [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/amjarino)


> 🎉 A curated collection of useful links, tutorials, and resources for the AnyType app – a knowledge management and organization tool. Explore guides, templates, and community-contributed content to enhance your experience with AnyType.

![logo](resources/temp-2.jpeg "AnyType Template")

## Contents

1. [My thoughts about AnyType and How I Learned It Quickly](#my-thoughts-about-anytype-and-how-i-learned-it-quickly)
2. [Core Concepts](#core-concepts)
   - [AnyType Categories](#anytype-categories)
   - [Objects In AnyType](#objects-in-anytype)
   - [Blocks](#blocks)
   - [Types](#types)
   - [Relations](#relations)
   - [Set In AnyType](#set-in-anytype)
   - [Collections](#collections)
   - [Equivalents names](#equivalents-names)
3. [Official Documentation](#official-documentation)
   - [Contacts](#contacts)
4. [Our Repo Tutorials and Resources](#our-repo-tutorials-and-resources)
5. [Youtube Tutorials](#youtube-tutorials)
6. [Articles](#articles)
7. [Community Templates](#community-templates)
8. [External Resources](#external-resources)
9. [Developer Tools & Ecosystem](#developer-tools--ecosystem)
10. [Contribution Guidelines](#contribution-guidelines)
11. [Contributors](#contributors)

---

# My thoughts about AnyType and How I Learned It Quickly  

- How Anytype stores Pages?
- Sets vs Collections?
- How to create a database?
- How to create Folder?
- How it connects Pages?
- Why it use technical terms rather than everyday words (Collections, Sets, Object, Graph, Relations, Type, Space, ...)?

## Core Concepts

### AnyType Categories

- **Groups**
  - Set: filtered by one Object type (notes...)
  - Collections: organize a variety of different objects types and `store` them in one place.

- **Objects**
  - Page
  - Books
  - Notes
  - ...

### Objects In AnyType

- In Anytype we have the concept that everything you create is an Object: Pages, Notes, Recipes, Books, Movies, Audio, Humans, everything!
- These are all Objects that are organized and categorized by Types
- You can connect different Types by Relations and see how this is visualized on the Graph

### Blocks

- Objects are made up of different types of blocks to organize your information
- The place where all of these Blocks live together is called the Canvas
- Anytype's block-based editor works very similarly to that of blogging sites or website builders

### Types

- Types are the classification system we use to categorize Objects
- Every object has a Type, which is defined at the time of Object creation (and can be changed later)
- Different Types are used to define Objects which are categorically different from each other
- Examples of Types you might have in your Graph: Task, Note, Book, Movie, Idea

### Relations

Relations are key to organizing and connecting your Objects and knowledge in Anytype. There are two functions that Relations serve in Anytype:

- Defining attributes: You can use Relations to define the characteristics of a certain Object
  - For example, when creating a Task in Anytype, you can add Relations such as Status: Done/Not Done, or Priority: Low, Medium, or High
  - If we were to imagine a database, Relations represent the column headers to each row (where column A is the Object)
  - Once you have set your attributes, it becomes possible to sort and filter your Objects according to the Relations you've defined in Set View
- Defining connections: You can also use Relations to link one Object to another
  - Returning to the example of a Task, you can add the Relation: Assignee, and assign another Object in your Anytype to this task
  - As above, you can view the Assignees as Relations in Set view, or in Graph view

### Set In AnyType

- A live search of all Objects which share a common Type or Relation
- Sets don't store Objects like regular databases
- Sets serve two primary functions: Organizing and Accessing Objects and Editing Objects quickly
- To find all pages where type is Notes, Create a `Set` based on Type which will display every Note you've created in Anytype
- If you have specific `notes` you'd like to frequently access, you can filter them based on Relations you've added to these notes using Set
- Set: For instance: Creation Date, Tags, or Priority. (In this sense, Relations behave like attributes)
- You can then pin your `Set` to your Favorites menu, where it will sit on your Sidebar, acting like a folder for all Objects that meet certain criteria
- Sets also provide a way to quickly edit Objects in a list View
- You can use multi-select Objects in Sets to delete multiple Objects at once, or to batch update the Object Type. Any Relations added to a Set in the Relation Menu (top right), will be adopted by all new Objects created with the "+ New Object" button
- **Toggle & Add Relations to Objects via Sets**:
  - Instead of adding Relations one-by-one to Objects, you can batch-add them to your Set by clicking the filters on the right side
  - Here you can toggle on/off any Relations that you would like to see, add another Relation or new relation, and edit the View of the Set here
  - You can add any Relations to be automatically added to your Objects, by adding them in the creation process of your Type

### Collections

- A folder-like structure where where you can visualize and batch edit objects of any type
- These are similar to Sets in their appearance and layout, however functioning differently
- Contrary to Sets, Collections are not filtered by Object Type but are in fact `open` to any Object Type
- Collections can be used to organize a variety of different objects and store them in one place
- You are not restricted to viewing only one Object Type at a time, this means you can have multiple different types within one collection
- In a Collection, you can organize all of this Types together seamlessly

---

## Equivalents names

|Anytype names | Sample Names |
|:-:|:-|
|`Space` | _Acount:_ [contain graph of objects] |
|`Object` | _Pages:_ [Pages, Notes, Recipes, Books, Movies, Audio, Humans, everything! ]|
|`Blocks`|[text, headings...]|
|`Types` |page type: [Task, Note,Book, Movie,Idea] |
|`Layouts`| Profile Type|
|`Templates`|each Type can support multiple Templates [reuse the same structures] |
|`Relations`| **Defining attribute** :sort and filter [Status: Done/Not Done,] ; **Defining connections:** link one Object to another[add the Relation: Assignee, and assign another Object in your Anytype to this task.], you can view the Assignees as Relations in Set view, or in Graph view.|
|`Backlinks`|Backlinks and forward links have been implemented as relations|
|`Library`| a place where you can find types, and relations|
|`Type Library`| used and anytype pages types|
|`Relation Library`|used and anytype pages Relations|
|`Links`|Link to another Object Directly  [/ or @] , or external [file:///Users..pdf]|
|`Graph`|visual design where you can see which Objects are connected together, and the direction everything flows, search for pages, and search and optimize some settings|
|`Sets`| A live search of all Objects which share a common Type or Relation,   Sets don't store Objects like regular databases, Organizing and Accessing Objects, |
|`Collections`|folders organize a variety of different objects and store them in one place|

---

## [<img src="resources/anytype-logo.webp" width="25" height="25">]() Official Documentation

- [Get the App](https://download.anytype.io/)
- [AnyType Documentation](https://docs.anytype.io/)
  - Explore the official documentation for in-depth information on using AnyType, its features, and best practices
- [Blog](https://blog.anytype.io/)
- [FAQ](https://anytype.io/faq)
- [join to contribute](https://anytype.io/contributors)
- [ANY Experience Gallery](https://gallery.any.coop/)
  - Explore experiences made by power users, Simply install to your space and boost up your workflow

### Contacts

 [X](https://twitter.com/AnytypeLabs) |  [github](https://github.com/anyproto) |  [telegram](https://t.me/anytype)

---

## Our Repo Tutorials and Resources

- [Quick Start with AnyType](Tutorial/Quick%20Start.md)
- [Comparison AnyType vs Notion Terms and Features](Tutorial/anytype-vs-notion-terms.md)
* [Markdown Cheat Sheet](Tutorial/markdown-cheat-sheet.md)

## Youtube Tutorials

- [AnyType Official Youtube channel](https://www.youtube.com/@Anytype/videos)
- [A step-by-step guide for beginners to kickstart their journey with AnyType.](https://www.youtube.com/@pianomacpower)
- [Our Review: Testing the PARA Method in Anytype](https://youtu.be/rgBS46Scw4Q?si=x2O78MTWyLh78epj)
- [Anytype tutorial - Offline Notes Initial Setup +Tips (Jan 2024)](https://youtu.be/Ts4PyVZ1R7o?si=Q0UhWjhmRX-Wmdxi)
- [Anytype: The Best Offline Alternative to Notion](https://youtu.be/pIWsKwEqG00?si=VmJh_ZXVbSa0L2LN)
- [Can this app dethrone Notion? | Anytype First Look](https://youtu.be/xOGjnjL1SLU?si=Kh6QCcFAzSFYvADf)
- [My beginners look at Anytype (not sponsored)](https://youtu.be/OZsLRcdjOlA?si=hVQoiLqntCk7yGN4)
- [3 Anytype HACKS You Didn’t Know!](https://youtu.be/Ru5iT8d1aeI?si=PYw6jVffgxasLnkm)
- [Learning anytype fundamentals](https://youtu.be/-dgOxSBpmfI?si=jtGbw02sEXSFajeR)
- [Anytype template - Daily Journal Experience (Jan 2024)](https://youtu.be/77KuRt9Z8dY?si=1C4aoH7zPQQPc5xl)
- [Anytype tutorial - Easy Folder Organization (Jan 2024)](https://youtu.be/Ja3Tk4eu048?si=-pRKEsaZabsoIb9j)
- [Anytype tutorial - How I Use Search, Tags, & Sets](https://youtu.be/Ja3Tk4eu048?si=nY_WeZssg-8JLAIg)
- [Sets vs collections inside Anytype](https://youtu.be/9-5JHmxny_Q?si=sECFM6oyJe7ebi4D)
- [How to make templates in anytype](https://youtu.be/DDXl7rkGxvs?si=CfoSBagZknTs7D5p)
- [Create databases in anytype](https://youtu.be/UpKEi7ZrH6c?si=EqdR1BAiFvSPZHOr)
- [My anytype system](https://youtu.be/o1oZw4Nu18E?si=nhsj_jeD_j4SCzXI)
- [Learn how relations work in Anytype](https://youtu.be/8FdApck0bm0?si=ilwNHx_ulxTmRV9D)
- [Anytype Analysis: The Pros & Cons + My Experience](https://youtu.be/oA6PAx0pGyw?si=Vl34TMKmOaRzQmv1)
- [My Simple Productivity System (for normal people)!](https://youtu.be/7M6bIeVbCqA?si=sePoa7oV-gmrhDlK)
<!-- - []() -->

---

## Articles

- [Why Anytype is the Future of Note-Taking](https://medium.com/predict/why-anytype-is-the-future-of-note-taking-b75a98688192)
- [Anytype App Review: A Notion Killing Notes App?](https://toolfinder.co/tools/anytype)
- [Anytype: An All-in-One Secure Open-Source App for Work and Productivity](https://news.itsfoss.com/anytype-open-beta/)
- [Anytype: Apple Notes on Steroids! | Review](https://shuomi.medium.com/anytype-apple-notes-on-steroids-review-4a7d3b654dbb)



---

## Community Templates

Browse and use templates created by the AnyType community to jumpstart your projects and workflows.

- [Project Management Template](./templates/project-management.md): A template for organizing and managing projects within AnyType

- [Book Notes Template](./templates/book-notes.md): Take structured notes on books you read using this template

---

## External Resources

Explore resources outside of official channels for additional insights and perspectives.

- [AnyType Reddit Community](https://www.reddit.com/r/AnyType/): Join the Reddit community to connect with other AnyType users, ask questions, and share your experiences

- [AnyType Blog](https://blog.anytype.io/): Read the official blog for updates, tips, and feature highlights

---
## Developer Tools & Ecosystem

> A curated list of SDKs, integrations, extensions, and CLI tools built around the Anytype API. For the full list, visit the [official examples overview](https://developers.anytype.io/docs/examples/overview).

### Official Developer Resources

- [Anytype API Docs](https://developers.anytype.io/) — Official API documentation, guides, and reference
- [Anytype API GitHub](https://github.com/anyproto/anytype-api) — Source and community project submissions
- [Anytype CLI](https://developers.anytype.io/docs/examples/featured/cli) — Run Anytype as a headless server for automation and scripting
- [Anytype MCP Server](https://developers.anytype.io/docs/examples/featured/mcp) — Integrate Anytype with AI assistants using the Model Context Protocol
- [Raycast Extension](https://developers.anytype.io/docs/examples/featured/raycast) — Manage your Anytype workspace directly from Raycast
- [Daily Journal in Python](https://developers.anytype.io/docs/examples/featured/journal) — Official example: create and manage a daily journal via the API

### SDKs & API Clients

| Project | Language |
|---------|----------|
| [Python Client for Anytype](https://developers.anytype.io/docs/examples/community/charlesneimog-anytype-client) | Python |
| [Anytype Go SDK](https://developers.anytype.io/docs/examples/community/epheo-anytype-go) | Go |
| [Anytype Python Client](https://developers.anytype.io/docs/examples/community/beaucronin-anytype-python-client) | Python (async) |
| [Anytype Rust Library](https://developers.anytype.io/docs/examples/community/lanesawyer-anytype_rs) | Rust |
| [Anytype.NET](https://developers.anytype.io/docs/examples/community/glabular-anytype-net) | .NET |

### Integrations & Automation

- [n8n Anytype Node](https://developers.anytype.io/docs/examples/community/splch-n8n-nodes-anytype) — Community n8n node for workflow automation with the Anytype API
- [Anytype MCP (Semantic Search)](https://developers.anytype.io/docs/examples/community/wethegreenpeople-anytype-mcp) — MCP server enabling semantic search and RAG over your Anytype documents
- [Anytype LangChain Document Loader](https://developers.anytype.io/docs/examples/community/littlehongman-anytype-loader) — Load Anytype documents into LangChain with sync/async and pagination support

### Extensions & CLI Tools

- [Save to Anytype](https://developers.anytype.io/docs/examples/community/lazjedi-save-to-anytype) — Browser extension to clip web pages and selected text as Markdown into Anytype
- [Global Search CLI](https://developers.anytype.io/docs/examples/community/mowbraym-anytype-global-search) — Command-line utility for cross-space search via the Anytype API


---

## Contribution Guidelines

Feel free to contribute by adding new links, tutorials, or resources. Follow these guidelines:

1. Fork the repository.
2. Create a new branch.
3. Add your content.
4. Create a pull request.

Let's build a comprehensive resource hub for the AnyType community together!

---

## Contributors

👏 A big thank you to the following individuals who have contributed to this Awesome Repo:

[<img src="https://avatars.githubusercontent.com/u/31408563?v=4" width="50" height="50">](https://github.com/amjarmed)
[<img src="https://avatars.githubusercontent.com/u/1857707?v=4" width="50" height="50">](https://github.com/desyncr)
[<img src="https://avatars.githubusercontent.com/mehrinshamim?v=4" width="50" height="50">](https://github.com/mehrinshamim)

---
[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/amjarmed)


## License

This project is licensed under the [MIT License](LICENSE).


**🤩 Happy organizing with AnyType!**



![logo](resources/temp-1.png "Template Example")
