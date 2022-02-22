# em

**em** is a process-oriented note-taking app that facilitates sensemaking flow.

> A flow state... is the mental state in which a person performing an activity is fully immersed in a feeling of energized focus, full involvement, and enjoyment in the process of the activity. <sup>[[1]](https://en.wikipedia.org/wiki/Flow_(psychology))</sup>

We can experience flow states with anything when the conditions are right. Athletes, musicians, programmers all experience flow. Why not also with sensemaking in our everyday lives? This includes journaling, note-taking, planning, outlining, analyzing, synthesizing, brainstorming, distilling, summarizing, consolidating... any cognitive-linguistic conceptual activity. Pen and paper have always enabled these activities. Yet digital technology is more than simulated paper. We can leverage virtuality to extend our symbolic processing capacities and enable more powerful and fluid sensemaking experiences. As social systems collapse, environmental threats heighten, and cultural change speeds up, we need good sensemaking and good sensemaking tools more than ever before.

**em** provides a personal thoughtspace coupled with interactive controls that facilitate the emergence of a conceptual flow state. **em** maps shortcuts and mobile gestures to semantic operations (what your mind is doing) rather than mechanical operations (what the computer is doing), creating a tight feedback loop between thinking and writing. 

## Vision

An embodied, cybernetic relationship with technology that extends our collective cognitive, linguistic, symbolic, and conceptual capacities so that we may more deeply, thoughtfully, and wisely make sense of ourselves and the world we live in.

## Ownership

**em** is released as public source under the [Do No Harm License](https://github.com/cybersemics/em/blob/dev/LICENSE.md). 

Development of **em** is funded by the Cybersemics Institute, a U.S.-based 501(c)(3) nonprofit founded by Raine Revere.

## Status

**em** is in alpha status.

## Objectives

**em** development is currently guided by five major objectives. Within the objectives, epics represent groups of related tasks that require significant development effort. Some of the key issues are included below, but please view the [Milestones](https://github.com/cybersemics/em/milestones) for an up-to-date list.

### ⚡️ 100k

**em** must be speedy and smooth up to 100,000 thoughts. This would allow a reasonably prolific thinker to use the app for 2-3 years. At time of writing, performance issues emerge around 10,000 thoughts, although **em** is actively being used by its founder with about 25,000 thoughts. Larger capacities must be adequately handled in the areas of performance, storage, and load times.

(For a lifetime of sensemaking, **em** should eventually support 1,000,000 thoughts or more.)

#### Epics:
- 🗽 Independence

  There are several architectural upgrades that involve refactoring the codebase into more "independent" pieces. Tight coupling in these areas represents a significant impediment to the goal of supporting 100,000 thoughts. Creating a solid architecture that can grow is essential to scaling thought capacity and achieving production-level performance.

  - ~Independent Edit [#495](https://github.com/cybersemics/em/issues/495)~
    - ~Changing a thought currently requires changing the context of all its descendants. This could involve hundreds or thousands of thoughts. Instead, changing a thought should only change its immediate connections.~
  - Independent Render [#188](https://github.com/cybersemics/em/issues/188)
    - Thoughts are currently rendered in the DOM as nested elements. Since ancestors are containers of descendants, they cannot be removed, even when they are no longer visible, as that would also remove all of their descendants. Instead, thoughts should be rendered as siblings and their x position controlled programmatically. This will not only allow hidden thoughts to not be rendered, but also more complex animations and transitions.
  - Independent Update [#304](https://github.com/cybersemics/em/issues/304), [#230](https://github.com/cybersemics/em/issues/230)
    - There are known syncing issues when editing on multiple devices that result in modified or even deleted thoughts. This is likely due to update collisions, as both `thoughtIndex[].contexts` and `contextIndex` use arrays which are not easily merged. Instead, thoughts and contexts should be stored as objects so that individual thoughts can be added/removed without potentially overwriting the other thoughts with a state that has been updated on another device. There may be other syncing issues, but this is a known problem that must be addressed first.

- 📉 Front-End Optimization

  Standard performance measurements and optimizations are needed to ensure a smooth and snappy user experience.

### ⚖️ Data Integrity

The user's data is sacred. Any risk of data loss or corruption is the highest priority. There are extensive unit tests for the front-end state (reducers), but data integrity issues can be introduced through timing issues with sync, multi-client interaction, undo/redo consistency, and local storage persistence.

### 🧠 Fluid Sensemaking

The features and capabilities of a sensemaking tool should be part of an integrated design that affords sensemaking flow. While many more features have been designed, these are the essential features necessary to use **em** as one's daily sensemaking platform.

#### Epics
- 🏙 Context View
  - [x] ~Initial~
  - [ ] Commands work across normal and context views [#320](https://github.com/cybersemics/em/issues/320)
  - [ ] Nested context views
- ~↗️ Import/Export~
  - [x] ~Clipboard~
  - [x] ~HTML~
  - [x] ~JSON [#714](https://github.com/cybersemics/em/issues/714)~
  - [x] ~Roam [#865](https://github.com/cybersemics/em/issues/865)~
  - [x] ~Plaintext~
  - [x] ~WorkFlowy~
- 📎 Linking
  - [ ] Inline Links [#869](https://github.com/cybersemics/em/issues/869)
- 📱 Multi-Device
  - [ ] Realtime sync
- ✏️ Recently Edited ~[#180](https://github.com/cybersemics/em/issues/180)~, ~[#323](https://github.com/cybersemics/em/issues/230)~, [#246](https://github.com/cybersemics/em/issues/246)
- 🙂 Onboarding Experience
  - [ ] Test tutorial
  - [ ] Improve help system
- Search [#317](https://github.com/cybersemics/em/issues/317) [#318](https://github.com/cybersemics/em/issues/318) [#874](https://github.com/cybersemics/em/issues/874)
- ~🛠 Toolbar~
  - [x] ~Initial~
- ~🔠 Sorting~
- 🗄 Table View
  - [x] ~Initial~
  - [ ] Fix nested table positioning [#467](https://github.com/cybersemics/em/issues/467)
  - [ ] Table descendants are indented too far [#471](https://github.com/cybersemics/em/issues/471)
- 🗑 Undo/Redo
  - [x] ~Basic [#105](https://github.com/cybersemics/em/issues/105)~
  - [ ] Persistence
  - [ ] History

### 📱 Native Mobile

**em** has been built mobile-first, offline-first from the start. However, significant work is required to adapt the codebase to work as a native app. The current plan is to use Expo + React Native Web to create a (mostly) shared codebase between native and web.

### 🏆 Trophy Codebase

**em** is open to contributors from the open source community. In order to cultivate developer engagement, the codebase should be robust, well-organized, follow best practices, offer an API, and keep up-to-date with relevant new libraries and techniques.

#### Epics
- ~🔀 Refactoring~
  - [x] ~Selectors [#483](https://github.com/cybersemics/em/issues/483)~
  - [x] ~Action-Creators [#511](https://github.com/cybersemics/em/issues/511)~
  - [x] ~Typescript [#519](https://github.com/cybersemics/em/issues/519)~
- ~✅ Testing ([Issues](https://github.com/cybersemics/em/issues?q=is%3Aissue+is%3Aopen+test+label%3Atest))~
  - [x] ~Initial [#244](https://github.com/cybersemics/em/issues/244)~
  - [x] ~Cursor and Browser Selection [#422](https://github.com/cybersemics/em/issues/422)~
  - [x] ~Continuous Integration~
- ~📝 [Documentation](https://cybersemics.github.io/em) [#668](https://github.com/cybersemics/em/issues/668)~
- ~🧮 Metaprogramming [#249](https://github.com/cybersemics/em/issues/249)~


## Future
- Collaboration
  - Publish
    - [x] ~Initial~
    - [ ] IPFS Pinning
    - [ ] Self hosting
    - [ ] Mutable
  - Share
    - [ ] Public
    - [ ] Permissioned
  - Collaborative Editing
- Import/Export
  - [ ] Google Docs import
  - [ ] Notion import
  - [ ] Roam import
- Integrations
  - [ ] API
  - [ ] Stand-Alone React Component
- UI
  - [ ] ngrams [#37](https://github.com/cybersemics/em/issues/37)
  - [ ] Autocomplete [#88](https://github.com/cybersemics/em/issues/88)
  - [ ] Split View [#201](https://github.com/cybersemics/em/issues/201)
